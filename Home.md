Step 1:
C:\projects\Gemini\GeminiWall\GeminiWall>npm update
GeminiWall@0.0.0 C:\projects\Gemini\GeminiWall\GeminiWall
+-- bcrypt-nodejs@0.0.3
+-- body-parser@1.15.0
+-- connect-flash@0.1.1
+-- cookie-parser@1.4.1
+-- express@4.13.4
+-- express-session@1.13.0
+-- method-override@2.3.5
+-- mongoose@4.4.14
+-- multer@1.1.0
+-- node-uuid@1.4.7
+-- passport@0.3.2
+-- passport-local@1.0.0
`-- swig@1.4.2

C:\projects\Gemini\GeminiWall\GeminiWall>dir
 Volume in drive C is OSDisk
 Volume Serial Number is ECD7-E2BD

 Directory of C:\projects\Gemini\GeminiWall\GeminiWall

05/03/2016  10:20 AM    <DIR>          .
05/03/2016  10:20 AM    <DIR>          ..
04/05/2016  08:04 PM                62 database.js
04/12/2016  07:42 PM    <DIR>          models
05/03/2016  10:21 AM    <DIR>          node_modules
04/08/2016  04:05 PM               465 package.json
04/06/2016  04:19 PM    <DIR>          passport
04/15/2016  04:05 PM    <DIR>          public
04/04/2016  07:15 PM    <DIR>          routes
04/06/2016  01:02 AM             1,326 server.js
04/15/2016  06:02 PM    <DIR>          views
               3 File(s)          1,853 bytes
               8 Dir(s)  102,733,418,496 bytes free

You need to create directory as C:\data\db\

So open new command prompt and run mongodb in one terminal
C:\Users\gi.gupta>"c:\Program Files\MongoDB\Server\3.2\bin\mongod.exe"
`2016-05-03T10:49:30.412+0530 I CONTROL  [main] Hotfix KB2731284 or later update is not installed, will zero-out data files`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] MongoDB starting : pid=7904 port=27017 dbpath=C:\data\db\ 64-bit host=GLTPM-W036`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] targetMinOS: Windows 7/Windows Server 2008 R2`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] db version v3.2.6`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] git version: 05552b562c7a0b3143a729aaa0838e558dc49b25`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] OpenSSL version: OpenSSL 1.0.1p-fips 9 Jul 2015`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] allocator: tcmalloc`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] modules: none`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] build environment:`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten]     distmod: 2008plus-ssl`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten]     distarch: x86_64`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten]     target_arch: x86_64`
`2016-05-03T10:49:30.414+0530 I CONTROL  [initandlisten] options: {}`
`2016-05-03T10:49:30.427+0530 I -        [initandlisten] Detected data files in C:\data\db\ created by the 'wiredTiger' storage engine, so setting the active storage engine to`
`2016-05-03T10:49:30.429+0530 I STORAGE  [initandlisten] wiredtiger_open config: create,cache_size=1G,session_max=20000,eviction=(threads_max=4),config_base=false,statistics=(f`
`chive=true,path=journal,compressor=snappy),file_manager=(close_idle_time=100000),checkpoint=(wait=60,log_size=2GB),statistics_log=(wait=0),`
`2016-05-03T10:49:30.998+0530 I NETWORK  [HostnameCanonicalizationWorker] Starting hostname canonicalization worker`
`2016-05-03T10:49:30.998+0530 I FTDC     [initandlisten] Initializing full-time diagnostic data capture with directory 'C:/data/db/diagnostic.data'`
`2016-05-03T10:49:31.000+0530 I NETWORK  [initandlisten] waiting for connections on port 27017`
`2016-05-03T10:49:40.766+0530 I NETWORK  [initandlisten] connection accepted from 127.0.0.1:57504 #1 (1 connection now open)`



Now run nodejs:
`C:\projects\Gemini\GeminiWall\GeminiWall>node server.js`
`Example app started listening at URL - http://localhost:8081, at Wed May 04 2016 13:49:26 GMT+0530 (India Standard Time)`
`statuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`Error:null`
`equest for showFriends received with user id - 5729ad01739d245439b4842d`
 `friendReqs: [],`
 `friends: [],`
 `__v: 0,`
 `username: 'gir',`
 `password: 'a0dbzLCF3nNJr4zDdU9yI8uf9WisPxnaxjKvko0Wm.4H8/JGM2kea6',`
 `email: 'girishgargdce@gmail.com',`
 `firstName: 'Girish',`
 `lastName: 'Gupta',`
 `phone: '100',`
 `_id: 5729ad01739d245439b4842d }`
`tatuses:{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`equest for showFriends received with user id - 5729ad01739d245439b4842d`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`ypeError: Cannot read property 'filename' of undefined`
   `at C:\projects\Gemini\GeminiWall\GeminiWall\routes\index.js:210:29`
   `at Layer.handle [as handle_request] (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\express\lib\router\layer.js:95:5)`
   `at next (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\express\lib\router\route.js:131:13)`
   `at Immediate.<anonymous> (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\multer\lib\make-middleware.js:52:37)`
   `at Immediate.immediate._onImmediate (timers.js:590:18)`
   `at tryOnImmediate (timers.js:543:15)`
   `at processImmediate [as _immediateCallback] (timers.js:523:5)`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'u can learn nodejs in few days ',`
 `statusPicName: '1462350348054.jpg',`
 `statuserPicName: '1462350118708.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b20c666709ec414252f4 },{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`equest for showFriends received with user id - 5729ad01739d245439b4842d`
`ypeError: Cannot read property 'filename' of undefined`
   `at C:\projects\Gemini\GeminiWall\GeminiWall\routes\index.js:362:65`
   `at Layer.handle [as handle_request] (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\express\lib\router\layer.js:95:5)`
   `at next (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\express\lib\router\route.js:131:13)`
   `at Immediate.<anonymous> (C:\projects\Gemini\GeminiWall\GeminiWall\node_modules\multer\lib\make-middleware.js:52:37)`
   `at Immediate.immediate._onImmediate (timers.js:590:18)`
   `at tryOnImmediate (timers.js:543:15)`
   `at processImmediate [as _immediateCallback] (timers.js:523:5)`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'u can learn nodejs in few days ',`
 `statusPicName: '1462350348054.jpg',`
 `statuserPicName: '1462350118708.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b20c666709ec414252f4 },{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`
`tatuses:{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'gytt',`
 `statusPicName: '1462352178972.jpg',`
 `statuserPicName: '1462350481677.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b932666709ec414252f5 },{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'u can learn nodejs in few days ',`
 `statusPicName: '1462350348054.jpg',`
 `statuserPicName: '1462350118708.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b20c666709ec414252f4 },{ likedBy: [],`
 `__v: 0,`
 `statusMessage: 'I m learning mongoDB',`
 `statusPicName: '1462350049895.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b0e1666709ec414252f3 },{ likedBy: [ '5729ad01739d245439b4842d' ],`
 `__v: 0,`
 `statusMessage: 'HI I am learning',`
 `statusPicName: '1462349848201.jpg',`
 `statuserLastName: 'Gupta',`
 `statuserFirstName: 'Girish',`
 `statuserId: '5729ad01739d245439b4842d',`
 `_id: 5729b01817cfe8984baff569 }`
`rror:null`




	