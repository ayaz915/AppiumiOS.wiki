[Appium] Welcome to Appium v1.7.2
[Appium] Appium REST http interface listener started on 0.0.0.0:4723
[HTTP] --> GET /wd/hub/sessions {}
[MJSONWP] Calling AppiumDriver.getSessions() with args: []
[MJSONWP] Responding to client with driver.getSessions() result: []
[HTTP] <-- GET /wd/hub/sessions 200 9 ms - 29 
[HTTP] --> POST /wd/hub/session {"desiredCapabilities":{"app":"/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app","automationName":"XCUITest","deviceName":"iPhone 6","platformName":"iOS","platformVersion":"11.2","newCommandTimeout":0,"connectHardwareKeyboard":true}}
[MJSONWP] Calling AppiumDriver.createSession() with args: [{"app":"/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app","automationName":"XCUITest","deviceName":"iPhone 6","platformName":"iOS","platformVersion":"11.2","newCommandTimeout":0,"connectHardwareKeyboard":true},null,null]
[BaseDriver] Event 'newSessionRequested' logged at 1517146320415 (19:02:00 GMT+0530 (IST))
[Appium] Creating new XCUITestDriver (v2.64.0) session
[Appium] Capabilities:
[Appium]   app: /Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app
[Appium]   automationName: XCUITest
[Appium]   deviceName: iPhone 6
[Appium]   platformName: iOS
[Appium]   platformVersion: 11.2
[Appium]   newCommandTimeout: 0
[Appium]   connectHardwareKeyboard: true
[BaseDriver] Session created with session id: 365e39b0-11c6-4c1a-8d1c-386793b54936
[XCUITest] Current user: 'mohammedikram'
[XCUITest] Current version of libimobiledevice: stable 1.2.0 (bottled), HEAD
[XCUITest] Xcode version set to '9.2' (tools v9.2.0.0.1.1510905681)
[XCUITest] iOS SDK Version set to '11.2'
[BaseDriver] Event 'xcodeDetailsRetrieved' logged at 1517146324303 (19:02:04 GMT+0530 (IST))
[iOSSim] Constructing iOS simulator for Xcode version 9.2 with udid 'FB948E45-BB97-4515-B303-8BFDD41CE952'
[XCUITest] Determining device to run tests on: udid: 'FB948E45-BB97-4515-B303-8BFDD41CE952', real device: false
[BaseDriver] Using local app '/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app'
[BaseDriver] Event 'appConfigured' logged at 1517146324604 (19:02:04 GMT+0530 (IST))
[XCUITest] Checking whether app '/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app' is actually present on file system
[XCUITest] App is present
[iOS] Getting bundle ID from app '/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app': 'com.droisys.qa.account360'
[BaseDriver] Event 'resetStarted' logged at 1517146324609 (19:02:04 GMT+0530 (IST))
[XCUITest] Not scrubbing third party app in anticipation of uninstall
[BaseDriver] Event 'resetComplete' logged at 1517146324744 (19:02:04 GMT+0530 (IST))
[XCUITest] Continuing without capturing logs: iOS Simulator with udid FB948E45-BB97-4515-B303-8BFDD41CE952 is not running
[XCUITest] Setting up simulator
[iOS] No reason to set locale
[iOS] No iOS / app preferences to set
[iOSSim] Matched 1 Simulator cache item for cleanup: /Users/mohammedikram/Library/Developer/CoreSimulator/Devices/FB948E45-BB97-4515-B303-8BFDD41CE952/data/Library/Caches/com.apple.mobile.installd.staging
[iOSSim] Setting common Simulator preferences to {"ConnectHardwareKeyboard":true}
[iOSSim] Updated FB948E45-BB97-4515-B303-8BFDD41CE952 Simulator preferences at '/Users/mohammedikram/Library/Preferences/com.apple.iphonesimulator.plist' with {"ConnectHardwareKeyboard":true}
[iOSSim] The count of running Simulator UI client instances is 0
[iOSSim] Booting Simulator with UDID FB948E45-BB97-4515-B303-8BFDD41CE952...
[iOSSim] Starting Simulator UI with command: open -Fn /Applications/Xcode.app/Contents/Developer/Applications/Simulator.app --args -CurrentDeviceUDID FB948E45-BB97-4515-B303-8BFDD41CE952 -ConnectHardwareKeyboard 1
[iOSSim] Simulator with UDID FB948E45-BB97-4515-B303-8BFDD41CE952 booted in 16 seconds
[BaseDriver] Event 'simStarted' logged at 1517146341861 (19:02:21 GMT+0530 (IST))
[XCUITest] Starting log capture for iOS Simulator with udid 'FB948E45-BB97-4515-B303-8BFDD41CE952', using 'xcrun simctl spawn FB948E45-BB97-4515-B303-8BFDD41CE952 log stream --style compact'
[BaseDriver] Event 'logCaptureStarted' logged at 1517146342980 (19:02:22 GMT+0530 (IST))
[XCUITest] Reset requested. Removing app with id 'com.droisys.qa.account360' from the device
[XCUITest] Installing '/Users/mohammedikram/Desktop/Software/Account360_Mobile.iOS.app' on Simulator with UUID 'FB948E45-BB97-4515-B303-8BFDD41CE952'...
[XCUITest] The app has been installed successfully.
[BaseDriver] Event 'appInstalled' logged at 1517146352992 (19:02:32 GMT+0530 (IST))
[XCUITest] Using WDA path: '/Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent'
[XCUITest] Using WDA agent: '/Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent.xcodeproj'
[XCUITest] No obsolete cached processes from previous WDA sessions listening on port 8100 have been found
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[XCUITest] WDA is not listening at 'http://localhost:8100/'
[BaseDriver] Event 'wdaStartAttempted' logged at 1517146353179 (19:02:33 GMT+0530 (IST))
[XCUITest] Launching WebDriverAgent on the device
[XCUITest] Carthage found: '/usr/local/bin/carthage'
[XCUITest] Killing running processes 'xcodebuild.*FB948E45-BB97-4515-B303-8BFDD41CE952, iproxy 8100, FB948E45-BB97-4515-B303-8BFDD41CE952.*XCTRunner' for the device FB948E45-BB97-4515-B303-8BFDD41CE952...
[XCUITest] 'pgrep -nif xcodebuild.*FB948E45-BB97-4515-B303-8BFDD41CE952' didn't detect any matching processes. Return code: 1
[XCUITest] 'pgrep -nif iproxy 8100' didn't detect any matching processes. Return code: 1
[XCUITest] 'pgrep -nif FB948E45-BB97-4515-B303-8BFDD41CE952.*XCTRunner' didn't detect any matching processes. Return code: 1
[XCUITest] Using Xcode 9.2, so fixing WDA codebase
[XCUITest] Beginning test with command 'xcodebuild build-for-testing test-without-building -project /Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent/WebDriverAgent.xcodeproj -scheme WebDriverAgentRunner -destination id=FB948E45-BB97-4515-B303-8BFDD41CE952 IPHONEOS_DEPLOYMENT_TARGET=11.2' in directory '/Applications/Appium.app/Contents/Resources/app/node_modules/appium/node_modules/appium-xcuitest-driver/WebDriverAgent'
[XCUITest] Output from xcodebuild will not be logged. To see xcode logging, use 'showXcodeLog' desired capability
[XCUITest] Waiting up to 60000ms for WebDriverAgent to start
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[XCUITest] Log file for xcodebuild test: /var/folders/s5/yq9kr_6d6l5g9wc0wpcs4b480000gn/T/com.apple.dt.XCTest/IDETestRunSession-F8B029AD-5812-413B-ABC9-396A43BA5C6E/WebDriverAgentRunner-0739A86B-E001-49E1-9B47-D8A5A774E479/Session-WebDriverAgentRunner-2018-01-28_190236-sVLjLG.log
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Proxying [GET /status] to [GET http://localhost:8100/status] with no body
[JSONWP Proxy] Got response with status 200: "{\n  \"value\" : {\n    \"state\" : \"success\",\n    \"os\" : {\n      \"name\" : \"iOS\",\n      \"version\" : \"11.2\",\n      \"sdkVersion\" : \"11.2\"\n    },\n    \"ios\" : {\n      \"simulatorVersion\" : \"11.2\",\n      \"ip\" : \"192.168.0.108\"\n    },\n    \"build\" : {\n      \"time\" : \"Jan 24 2018 13:58:42\"\n    }\n  },\n  \"sessionId\" : \"6774C2D6-2CC6-45C2-9D13-34D18C1CCE46\",\n  \"status\" : 0\n}"
[XCUITest] WebDriverAgent running on ip '192.168.0.108'
[XCUITest] WebDriverAgent successfully started after 10297ms
[BaseDriver] Event 'wdaSessionAttempted' logged at 1517146363672 (19:02:43 GMT+0530 (IST))
[XCUITest] Sending createSession command to WDA
[JSONWP Proxy] Proxying [POST /session] to [POST http://localhost:8100/session] with body: {"desiredCapabilities":{"bundleId":"com.droisys.qa.account360","arguments":[],"environment":{},"shouldWaitForQuiescence":true,"shouldUseTestManagerForVisibilityDetection":false,"maxTypingFrequency":60,"shouldUseSingletonTestManager":true}}
[JSONWP Proxy] Got response with status 200: {"value":"Failed to launch com.droisys.qa.account360 application","sessionId":"6774C2D6-2CC6-45C2-9D13-34D18C1CCE46","status":13}
[XCUITest] Failed to create WDA session. Retrying...
[BaseDriver] Event 'wdaSessionAttempted' logged at 1517146546471 (19:05:46 GMT+0530 (IST))
[XCUITest] Sending createSession command to WDA
[JSONWP Proxy] Proxying [POST /session] to [POST http://localhost:8100/session] with body: {"desiredCapabilities":{"bundleId":"com.droisys.qa.account360","arguments":[],"environment":{},"shouldWaitForQuiescence":true,"shouldUseTestManagerForVisibilityDetection":false,"maxTypingFrequency":60,"shouldUseSingletonTestManager":true}}