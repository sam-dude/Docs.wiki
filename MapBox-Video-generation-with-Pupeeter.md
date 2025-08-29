# Implementation: Node.js + Puppeteer Service

### 1. Create Node.js Video Service

`
// server/src/services/mapboxVideoService.js
const puppeteer = require('puppeteer');
const ffmpeg = require('fluent-ffmpeg');
const path = require('path');
const fs = require('fs').promises;

class MapboxVideoService {
  constructor() {
    this.outputDir = path.join(__dirname, '../output');
    this.framesDir = path.join(__dirname, '../frames');
  }

  async generateVideo(routeData, options = {}) {
    const {
      coordinates,
      activityType = 'walking',
      activityName = 'Journey',
      animationDuration = 30,
      resolution = '1080p',
      frameRate = 15
    } = { ...routeData, ...options };

    console.log('🎬 Starting Puppeteer video generation...');
    
    const sessionId = `video_${Date.now()}`;
    const sessionFramesDir = path.join(this.framesDir, sessionId);
    
    try {
      // Create directories
      await fs.mkdir(sessionFramesDir, { recursive: true });
      await fs.mkdir(this.outputDir, { recursive: true });

      // Generate HTML template
      const html = this.generateMapboxHTML(coordinates, {
        activityType,
        activityName,
        animationDuration,
        frameRate
      });

      // Launch Puppeteer
      const browser = await puppeteer.launch({
        headless: true,
        args: [
          '--no-sandbox',
          '--disable-setuid-sandbox',
          '--disable-dev-shm-usage',
          '--disable-gpu',
          '--window-size=720,1280'
        ]
      });

      const page = await browser.newPage();
      
      // Set viewport for mobile aspect ratio
      await page.setViewport({ 
        width: 720, 
        height: 1280,
        deviceScaleFactor: 1
      });

      // Set up frame capture
      let frameCount = 0;
      const frames = [];
      
      // Listen for frame capture messages from the page
      page.on('console', async (msg) => {
        if (msg.text().startsWith('FRAME_CAPTURE:')) {
          try {
            const frameData = msg.text().replace('FRAME_CAPTURE:', '');
            const frameNumber = frameCount++;
            const framePath = path.join(sessionFramesDir, `frame_${frameNumber.toString().padStart(6, '0')}.jpg`);
            
            // Convert base64 to image file
            const base64Data = frameData.split(',')[1];
            await fs.writeFile(framePath, base64Data, 'base64');
            
            frames.push(framePath);
            console.log(`📸 Frame ${frameNumber} captured`);
          } catch (error) {
            console.warn('Frame capture error:', error);
          }
        }
      });

      // Load the HTML content
      await page.setContent(html, { waitUntil: 'networkidle0' });
      
      // Wait for Mapbox to load and start animation
      await page.waitForFunction(() => window.mapboxReady === true, { timeout: 30000 });
      
      console.log('🗺️ Mapbox loaded, starting animation...');
      
      // Start the animation and frame capture
      await page.evaluate(() => window.startAnimationWithCapture());
      
      // Wait for animation to complete
      const animationTimeout = (animationDuration + 10) * 1000; // Add 10s buffer
      await page.waitForFunction(
        () => window.animationCompleted === true, 
        { timeout: animationTimeout }
      );
      
      await browser.close();
      
      console.log(`🎞️ Animation complete! Captured ${frames.length} frames`);
      
      if (frames.length < 10) {
        throw new Error(`Insufficient frames: ${frames.length}`);
      }

      // Create video using FFmpeg
      const videoPath = await this.createVideoFromFrames(frames, sessionId, {
        frameRate,
        resolution
      });

      // Cleanup frames
      await fs.rm(sessionFramesDir, { recursive: true, force: true });

      return {
        success: true,
        videoPath,
        frameCount: frames.length,
        sessionId
      };

    } catch (error) {
      console.error('❌ Video generation failed:', error);
      
      // Cleanup on error
      try {
        await fs.rm(sessionFramesDir, { recursive: true, force: true });
      } catch (cleanupError) {
        console.warn('Cleanup failed:', cleanupError);
      }

      return {
        success: false,
        error: error.message,
        sessionId
      };
    }
  }

  generateMapboxHTML(coordinates, options) {
    const { activityType, activityName, animationDuration, frameRate } = options;
    const captureInterval = 1000 / frameRate; // ms between captures

    return `
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>MapMotion 3D Journey</title>
    <meta name="viewport" content="initial-scale=1,maximum-scale=1,user-scalable=no">
    <script src="https://api.mapbox.com/mapbox-gl-js/v3.0.1/mapbox-gl.js"></script>
    <link href="https://api.mapbox.com/mapbox-gl-js/v3.0.1/mapbox-gl.css" rel="stylesheet">
    <style>
        body { 
            margin: 0; 
            padding: 0; 
            overflow: hidden; 
            background: #000;
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
        }
        
        #map { 
            position: absolute; 
            top: 0; 
            bottom: 0; 
            width: 100%; 
            height: 100vh;
        }
        
        .overlay-container {
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            pointer-events: none;
            z-index: 1000;
        }
        
        .journey-header {
            position: absolute;
            top: 30px;
            left: 20px;
            right: 20px;
            background: rgba(0, 0, 0, 0.8);
            padding: 16px 20px;
            border-radius: 16px;
            border: 1px solid rgba(255, 107, 53, 0.6);
            backdrop-filter: blur(10px);
        }
        
        .journey-title {
            color: #FFFFFF;
            font-size: 20px;
            font-weight: bold;
            margin: 0 0 4px 0;
        }
        
        .journey-type {
            color: #FF6B35;
            font-size: 14px;
            font-weight: 600;
            text-transform: uppercase;
            margin: 0;
        }
        
        .progress-container {
            position: absolute;
            top: 120px;
            left: 20px;
            right: 20px;
            background: rgba(0, 0, 0, 0.8);
            padding: 12px 16px;
            border-radius: 12px;
            backdrop-filter: blur(10px);
            display: flex;
            align-items: center;
            gap: 12px;
        }
        
        .progress-text {
            color: #FFFFFF;
            font-size: 14px;
            font-weight: bold;
            min-width: 40px;
        }
        
        .progress-bar {
            flex: 1;
            height: 4px;
            background: rgba(255, 255, 255, 0.2);
            border-radius: 2px;
            overflow: hidden;
        }
        
        .progress-fill {
            height: 100%;
            background: #FF6B35;
            border-radius: 2px;
            width: 0%;
            transition: width 0.3s ease;
        }
        
        .brand-watermark {
            position: absolute;
            bottom: 30px;
            right: 20px;
            background: rgba(255, 107, 53, 0.95);
            padding: 12px 16px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.2);
        }
        
        .brand-text {
            color: #FFFFFF;
            font-size: 16px;
            font-weight: bold;
            margin: 0;
        }
        
        .brand-subtext {
            color: #FFFFFF;
            font-size: 10px;
            opacity: 0.9;
            margin: 2px 0 0 0;
        }
        
        .recording-indicator {
            position: absolute;
            top: 30px;
            right: 20px;
            background: rgba(239, 68, 68, 0.9);
            padding: 8px 12px;
            border-radius: 20px;
            display: flex;
            align-items: center;
            gap: 6px;
        }
        
        .recording-dot {
            width: 8px;
            height: 8px;
            background: #FFFFFF;
            border-radius: 50%;
            animation: pulse 1.5s infinite;
        }
        
        .recording-text {
            color: #FFFFFF;
            font-size: 12px;
            font-weight: bold;
            letter-spacing: 0.5px;
        }
        
        @keyframes pulse {
            0%, 50% { opacity: 1; }
            25%, 75% { opacity: 0.5; }
        }
    </style>
</head>
<body>
    <div id="map"></div>
    
    <div class="overlay-container">
        <div class="journey-header">
            <h1 class="journey-title">${activityName}</h1>
            <p class="journey-type">${activityType}</p>
        </div>
        
        <div class="progress-container">
            <span class="progress-text" id="progressText">0%</span>
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill"></div>
            </div>
        </div>
        
        <div class="recording-indicator">
            <div class="recording-dot"></div>
            <span class="recording-text">RECORDING</span>
        </div>
        
        <div class="brand-watermark">
            <p class="brand-text">MapMotion</p>
            <p class="brand-subtext">3D Journey</p>
        </div>
    </div>

    <script>
        let map;
        let isCapturing = false;
        let frameCount = 0;
        let animationStartTime = 0;
        
        const coordinates = ${JSON.stringify(coordinates)};
        const animationDuration = ${animationDuration * 1000};
        const captureInterval = ${captureInterval};
        
        window.mapboxReady = false;
        window.animationCompleted = false;
        
        function captureFrame() {
            if (!isCapturing || !map) return;
            
            try {
                const canvas = map.getCanvas();
                const dataUrl = canvas.toDataURL('image/jpeg', 0.95);
                
                frameCount++;
                console.log('FRAME_CAPTURE:' + dataUrl);
                
            } catch (error) {
                console.error('Frame capture failed:', error);
            }
        }
        
        function updateProgress(progress) {
            const progressPercent = Math.round(progress * 100);
            
            document.getElementById('progressText').textContent = progressPercent + '%';
            document.getElementById('progressFill').style.width = progressPercent + '%';
        }
        
        window.startAnimationWithCapture = async function() {
            console.log('🎬 Starting animation with frame capture');
            
            isCapturing = true;
            animationStartTime = Date.now();
            
            // Start frame capture loop
            const captureLoop = setInterval(captureFrame, captureInterval);
            
            try {
                // Perform the 3D animation
                await performGroundLevelJourney();
                
                // Stop capturing
                isCapturing = false;
                clearInterval(captureLoop);
                
                // Final frame
                setTimeout(() => {
                    captureFrame();
                    window.animationCompleted = true;
                    console.log('🎉 Animation and capture completed');
                }, 500);
                
            } catch (error) {
                isCapturing = false;
                clearInterval(captureLoop);
                console.error('Animation error:', error);
            }
        };
        
        async function performGroundLevelJourney() {
            // Your existing animation logic here...
            // (Copy from your WebView animation)
            
            const smoothingFactor = Math.max(1, Math.floor(coordinates.length / 30));
            const smoothCoordinates = coordinates.filter((_, index) => index % smoothingFactor === 0);
            
            if (smoothCoordinates[0] !== coordinates[0]) {
                smoothCoordinates.unshift(coordinates[0]);
            }
            if (smoothCoordinates[smoothCoordinates.length - 1] !== coordinates[coordinates.length - 1]) {
                smoothCoordinates.push(coordinates[coordinates.length - 1]);
            }
            
            const segmentDuration = animationDuration * 0.7 / smoothCoordinates.length;
            
            // Initial overview
            await map.flyTo({
                center: [coordinates[0].longitude, coordinates[0].latitude],
                zoom: 14,
                pitch: 45,
                duration: animationDuration * 0.1
            });
            
            updateProgress(0.1);
            
            // Main journey
            for (let i = 0; i < smoothCoordinates.length; i++) {
                const coord = smoothCoordinates[i];
                const progress = 0.1 + (i / (smoothCoordinates.length - 1)) * 0.7;
                
                let bearing = 0;
                if (i < smoothCoordinates.length - 1) {
                    const next = smoothCoordinates[i + 1];
                    const dLng = next.longitude - coord.longitude;
                    const dLat = next.latitude - coord.latitude;
                    bearing = Math.atan2(dLng, dLat) * (180 / Math.PI);
                }
                
                await map.flyTo({
                    center: [coord.longitude, coord.latitude],
                    zoom: 16.5,
                    pitch: 70,
                    bearing: bearing,
                    duration: segmentDuration
                });
                
                updateProgress(progress);
                await new Promise(resolve => setTimeout(resolve, 100));
            }
            
            // Final pan
            const endCoord = coordinates[coordinates.length - 1];
            const panSteps = 6;
            const panDuration = animationDuration * 0.2 / panSteps;
            
            for (let i = 0; i <= panSteps; i++) {
                const panProgress = i / panSteps;
                const overallProgress = 0.8 + (panProgress * 0.2);
                
                await map.flyTo({
                    center: [endCoord.longitude, endCoord.latitude],
                    zoom: 15.5 + Math.sin(panProgress * Math.PI) * 0.3,
                    pitch: 60,
                    bearing: 360 * panProgress,
                    duration: panDuration
                });
                
                updateProgress(overallProgress);
                await new Promise(resolve => setTimeout(resolve, 100));
            }
        }
        
        function initializeMap() {
            console.log('🗺️ Initializing Mapbox map...');
            
            mapboxgl.accessToken = 'YOUR_MAPBOX_TOKEN';
            
            map = new mapboxgl.Map({
                container: 'map',
                style: 'mapbox://styles/mapbox/satellite-streets-v12',
                center: [coordinates[0]?.longitude || -74.0066, coordinates[0]?.latitude || 40.7135],
                zoom: 12,
                pitch: 60,
                bearing: 0,
                antialias: true
            });
            
            map.on('load', () => {
                console.log('🗺️ Map loaded, adding 3D terrain...');
                
                // Add 3D terrain
                map.addSource('mapbox-dem', {
                    type: 'raster-dem',
                    url: 'mapbox://mapbox.mapbox-terrain-dem-v1',
                    tileSize: 512,
                    maxzoom: 14
                });
                
                map.setTerrain({ 
                    source: 'mapbox-dem', 
                    exaggeration: 2.0 
                });
                
                // Add sky layer
                map.addLayer({
                    id: 'sky',
                    type: 'sky',
                    paint: {
                        'sky-type': 'atmosphere',
                        'sky-atmosphere-sun': [0.0, 75.0],
                        'sky-atmosphere-sun-intensity': 15
                    }
                });
                
                // Add route
                if (coordinates.length > 0) {
                    const routeCoordinates = coordinates.map(coord => [coord.longitude, coord.latitude]);
                    
                    map.addSource('route', {
                        type: 'geojson',
                        data: {
                            type: 'Feature',
                            geometry: {
                                type: 'LineString',
                                coordinates: routeCoordinates
                            }
                        }
                    });
                    
                    map.addLayer({
                        id: 'route-line',
                        type: 'line',
                        source: 'route',
                        layout: {
                            'line-join': 'round',
                            'line-cap': 'round'
                        },
                        paint: {
                            'line-color': '#FF6B35',
                            'line-width': 4,
                            'line-opacity': 0.9
                        }
                    });
                }
                
                console.log('✅ Map setup complete');
                window.mapboxReady = true;
            });
            
            map.on('error', (e) => {
                console.error('Map error:', e);
            });
        }
        
        // Initialize when page loads
        window.addEventListener('load', function() {
            setTimeout(initializeMap, 1000);
        });
    </script>
</body>
</html>`;
  }

  async createVideoFromFrames(frames, sessionId, options) {
    const { frameRate = 15, resolution = '1080p' } = options;
    const outputPath = path.join(this.outputDir, `mapmotion_${sessionId}.mp4`);
    
    return new Promise((resolve, reject) => {
      const command = ffmpeg();
      
      // Add frames as input
      frames.forEach((framePath, index) => {
        command.input(framePath);
      });
      
      command
        .inputFPS(frameRate)
        .outputFPS(frameRate)
        .videoCodec('libx264')
        .outputOptions([
          '-pix_fmt yuv420p',
          '-preset medium',
          '-crf 20',
          '-movflags +faststart'
        ])
        .size('720x1280')
        .output(outputPath)
        .on('start', (commandLine) => {
          console.log('🎬 FFmpeg started:', commandLine);
        })
        .on('progress', (progress) => {
          console.log(`🎞️ Processing: ${Math.round(progress.percent || 0)}%`);
        })
        .on('end', () => {
          console.log('✅ Video created:', outputPath);
          resolve(outputPath);
        })
        .on('error', (error) => {
          console.error('❌ FFmpeg error:', error);
          reject(error);
        })
        .run();
    });
  }
}

module.exports = MapboxVideoService;
`

### 2. Express API Endpoint

`// server/src/routes/video.js
const express = require('express');
const MapboxVideoService = require('../services/mapboxVideoService');
const router = express.Router();

router.post('/generate', async (req, res) => {
  try {
    const { coordinates, activityType, activityName, options = {} } = req.body;
    
    if (!coordinates || coordinates.length < 2) {
      return res.status(400).json({
        success: false,
        error: 'Invalid coordinates provided'
      });
    }
    
    const videoService = new MapboxVideoService();
    const result = await videoService.generateVideo({
      coordinates,
      activityType,
      activityName
    }, options);
    
    if (result.success) {
      // Return download URL or file path
      res.json({
        success: true,
        videoUrl: `/api/video/download/${result.sessionId}`,
        frameCount: result.frameCount
      });
    } else {
      res.status(500).json(result);
    }
    
  } catch (error) {
    console.error('Video generation error:', error);
    res.status(500).json({
      success: false,
      error: error.message
    });
  }
});

module.exports = router;`