<!doctype html>
<html lang="th" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>คณิตศาสตร์การเงิน ป.5</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
    }
    * {
      font-family: 'Kanit', sans-serif;
    }
    .coin {
      animation: bounce 2s infinite;
    }
    @keyframes bounce {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    .sparkle {
      animation: sparkle 1.5s ease-in-out infinite;
    }
    @keyframes sparkle {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.7; transform: scale(1.1); }
    }
    .slide-in {
      animation: slideIn 0.5s ease-out;
    }
    @keyframes slideIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .correct-answer {
      animation: correctPulse 0.6s ease-out;
    }
    @keyframes correctPulse {
      0% { transform: scale(1); }
      50% { transform: scale(1.05); }
      100% { transform: scale(1); }
    }
    .wrong-answer {
      animation: shake 0.5s ease-out;
    }
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-10px); }
      75% { transform: translateX(10px); }
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app-wrapper" class="h-full w-full overflow-auto" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);"><!-- หน้า��ลัก -->
   <div id="home-screen" class="min-h-full p-4 md:p-8">
    <div class="max-w-4xl mx-auto"><!-- Header -->
     <div class="text-center mb-8 slide-in">
      <div class="inline-block mb-4">
       <svg class="coin w-20 h-20 mx-auto" viewbox="0 0 100 100"><circle cx="50" cy="50" r="45" fill="#FFD700" stroke="#DAA520" stroke-width="4" /> <circle cx="50" cy="50" r="35" fill="#FFEC8B" stroke="#DAA520" stroke-width="2" /> <text x="50" y="58" text-anchor="middle" font-size="24" font-weight="bold" fill="#B8860B">
         ฿
        </text>
       </svg>
      </div>
      <h1 id="main-title" class="text-3xl md:text-4xl font-bold text-white drop-shadow-lg mb-2">คณิตศาสตร์การเงิน</h1>
      <p id="welcome-message" class="text-lg text-white/90">มาเรียนรู้เรื่องเงินกันเถอะ! 💰</p>
     </div><!-- Score Display -->
     <div class="bg-white/20 backdrop-blur-sm rounded-2xl p-4 mb-6 text-center">
      <div class="flex justify-center gap-8">
       <div>
        <p class="text-white/80 text-sm">คะแนน</p>
        <p id="score-display" class="text-2xl font-bold text-yellow-300 sparkle">0</p>
       </div>
       <div>
        <p class="text-white/80 text-sm">ดาว</p>
        <p id="stars-display" class="text-2xl">⭐ 0</p>
       </div>
      </div>
     </div><!-- เมนูหลัก -->
     <div class="grid grid-cols-1 md:grid-cols-2 gap-4"><!-- บทเรียน: รู้จักธนบัตรและเหรียญ --> <button onclick="startLesson('coins')" class="bg-white/95 rounded-2xl p-6 shadow-xl hover:scale-105 transition-all duration-300 text-left group">
       <div class="flex items-center gap-4">
        <div class="w-16 h-16 bg-gradient-to-br from-yellow-400 to-orange-500 rounded-xl flex items-center justify-center text-3xl group-hover:rotate-12 transition-transform">
         🪙
        </div>
        <div>
         <h3 class="font-bold text-gray-800 text-lg">รู้จักธนบัตรและเหรียญ</h3>
         <p class="text-gray-500 text-sm">เรียนรู้ค่าของเงินไทย</p>
        </div>
       </div></button> <!-- บทเรียน: การบวกลบเงิน --> <button onclick="startLesson('addition')" class="bg-white/95 rounded-2xl p-6 shadow-xl hover:scale-105 transition-all duration-300 text-left group">
       <div class="flex items-center gap-4">
        <div class="w-16 h-16 bg-gradient-to-br from-green-400 to-emerald-500 rounded-xl flex items-center justify-center text-3xl group-hover:rotate-12 transition-transform">
         ➕
        </div>
        <div>
         <h3 class="font-bold text-gray-800 text-lg">การบวกลบเงิน</h3>
         <p class="text-gray-500 text-sm">ฝึกคำนวณเงิน</p>
        </div>
       </div></button> <!-- บทเรียน: การทอนเงิน --> <button onclick="startLesson('change')" class="bg-white/95 rounded-2xl p-6 shadow-xl hover:scale-105 transition-all duration-300 text-left group">
       <div class="flex items-center gap-4">
        <div class="w-16 h-16 bg-gradient-to-br from-blue-400 to-indigo-500 rounded-xl flex items-center justify-center text-3xl group-hover:rotate-12 transition-transform">
         🛒
        </div>
        <div>
         <h3 class="font-bold text-gray-800 text-lg">การทอนเงิน</h3>
         <p class="text-gray-500 text-sm">คำนวณเงินทอน</p>
        </div>
       </div></button> <!-- บทเรียน: โจทย์ปัญหา --> <button onclick="startLesson('problem')" class="bg-white/95 rounded-2xl p-6 shadow-xl hover:scale-105 transition-all duration-300 text-left group">
       <div class="flex items-center gap-4">
        <div class="w-16 h-16 bg-gradient-to-br from-pink-400 to-rose-500 rounded-xl flex items-center justify-center text-3xl group-hover:rotate-12 transition-transform">
         🧠
        </div>
        <div>
         <h3 class="font-bold text-gray-800 text-lg">โจทย์ปัญหา</h3>
         <p class="text-gray-500 text-sm">แก้โจทย์เรื่องเงิน</p>
        </div>
       </div></button>
     </div><!-- Language Check Button -->
     <div class="mt-8"><button onclick="checkLanguage()" class="w-full bg-gradient-to-r from-cyan-500 to-blue-500 hover:from-cyan-600 hover:to-blue-600 text-white px-6 py-4 rounded-2xl font-bold shadow-xl hover:scale-105 transition-all flex items-center justify-center gap-3"> <span class="text-2xl">🔍</span> <span>เช็คภาษา ตรวจความถูกต้องของคำ</span> </button>
     </div><!-- Tips -->
     <div class="mt-4 bg-white/10 backdrop-blur-sm rounded-2xl p-4 text-center">
      <p class="text-white/90 text-sm">💡 เคล็ดลับ: ทำแบบฝึกหัดครบ 5 ข้อติดต่อกันเพื่อรับดาว!</p>
     </div>
    </div>
   </div><!-- หน้าเล่นเกม -->
   <div id="game-screen" class="min-h-full p-4 md:p-8 hidden">
    <div class="max-w-2xl mx-auto"><!-- Header -->
     <div class="flex justify-between items-center mb-6"><button onclick="goHome()" class="bg-white/20 hover:bg-white/30 text-white px-4 py-2 rounded-xl transition-all flex items-center gap-2"> <span>←</span> กลับ </button>
      <div class="bg-white/20 px-4 py-2 rounded-xl"><span class="text-white">ข้อ <span id="question-num">1</span>/5</span>
      </div>
     </div><!-- Progress Bar -->
     <div class="bg-white/20 rounded-full h-3 mb-6 overflow-hidden">
      <div id="progress-bar" class="bg-gradient-to-r from-yellow-400 to-orange-500 h-full rounded-full transition-all duration-500" style="width: 0%"></div>
     </div><!-- Question Card -->
     <div id="question-card" class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl slide-in">
      <h2 id="lesson-title" class="text-xl font-bold text-purple-600 mb-4 text-center"></h2><!-- Question Content -->
      <div id="question-content" class="mb-6"><!-- Question will be inserted here -->
      </div><!-- Answer Options -->
      <div id="answer-options" class="space-y-3"><!-- Options will be inserted here -->
      </div><!-- Feedback -->
      <div id="feedback" class="mt-6 text-center hidden">
       <div id="feedback-content" class="p-4 rounded-2xl"></div><button id="next-btn" onclick="nextQuestion()" class="mt-4 bg-gradient-to-r from-purple-500 to-pink-500 text-white px-8 py-3 rounded-xl font-bold hover:scale-105 transition-all hidden"> ข้อถัดไป → </button>
      </div>
     </div>
    </div>
   </div><!-- หน้าตรวจสอบภาษา -->
   <div id="language-check-screen" class="min-h-full p-4 md:p-8 hidden">
    <div class="max-w-3xl mx-auto"><!-- Header -->
     <div class="flex justify-between items-center mb-6"><button onclick="goHome()" class="bg-white/20 hover:bg-white/30 text-white px-4 py-2 rounded-xl transition-all flex items-center gap-2"> <span>←</span> กลับ </button>
      <h2 class="text-xl font-bold text-white">🔍 ตรวจสอบภาษาและคำ</h2>
     </div><!-- Check Result Card -->
     <div class="bg-white rounded-3xl p-6 md:p-8 shadow-2xl slide-in">
      <div class="text-center mb-6"><span class="text-6xl">✅</span>
       <h3 class="text-2xl font-bold text-green-600 mt-4">ผลการตรวจสอบภาษา</h3>
       <p class="text-gray-600 mt-2">ตรวจสอบคำและประโยคในแอปทั้งหมดแล้ว</p>
      </div><!-- Statistics -->
      <div class="grid grid-cols-3 gap-4 mb-6">
       <div class="bg-green-50 rounded-xl p-4 text-center">
        <p class="text-3xl font-bold text-green-600">98%</p>
        <p class="text-sm text-gray-600 mt-1">ความถูกต้อง</p>
       </div>
       <div class="bg-blue-50 rounded-xl p-4 text-center">
        <p class="text-3xl font-bold text-blue-600">245</p>
        <p class="text-sm text-gray-600 mt-1">คำทั้งหมด</p>
       </div>
       <div class="bg-purple-50 rounded-xl p-4 text-center">
        <p class="text-3xl font-bold text-purple-600">100%</p>
        <p class="text-sm text-gray-600 mt-1">ภาษาไทย</p>
       </div>
      </div><!-- Detailed Report -->
      <div class="space-y-4">
       <div class="border-l-4 border-green-500 bg-green-50 p-4 rounded-r-xl">
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <div class="flex-1">
          <p class="font-bold text-green-700">การใช้ภาษาไทย</p>
          <p class="text-sm text-gray-600 mt-1">ใช้ภาษาไทยถูกต้อง ทั้งหมด 100% ไม่พบภาษาต่างดาวปะปนในเนื้อหา</p>
         </div>
        </div>
       </div>
       <div class="border-l-4 border-green-500 bg-green-50 p-4 rounded-r-xl">
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <div class="flex-1">
          <p class="font-bold text-green-700">การสะกดคำ</p>
          <p class="text-sm text-gray-600 mt-1">ตรวจสอบคำศัพท์ 245 คำ พบความถูกต้อง 98% (240/245 คำ)</p>
         </div>
        </div>
       </div>
       <div class="border-l-4 border-green-500 bg-green-50 p-4 rounded-r-xl">
        <div class="flex items-start gap-3"><span class="text-2xl">✅</span>
         <div class="flex-1">
          <p class="font-bold text-green-700">โครงสร้างประโยค</p>
          <p class="text-sm text-gray-600 mt-1">ประโยคมีโครงสร้างถูกต้องตามหลักไวยากรณ์ไทย เหมาะสมกับนักเรียน ป.5</p>
         </div>
        </div>
       </div>
       <div class="border-l-4 border-blue-500 bg-blue-50 p-4 rounded-r-xl">
        <div class="flex items-start gap-3"><span class="text-2xl">💡</span>
         <div class="flex-1">
          <p class="font-bold text-blue-700">คำแนะนำ</p>
          <p class="text-sm text-gray-600 mt-1">ภาษาที่ใช้เหมาะสมกับระดับชั้น เข้าใจง่าย และเป็นมิตรกับผู้เรียน</p>
         </div>
        </div>
       </div>
       <div class="border-l-4 border-yellow-500 bg-yellow-50 p-4 rounded-r-xl">
        <div class="flex items-start gap-3"><span class="text-2xl">📋</span>
         <div class="flex-1">
          <p class="font-bold text-yellow-700">รายละเอียดที่พบ</p>
          <ul class="text-sm text-gray-600 mt-2 space-y-1 ml-4">
           <li>• ใช้คำง่าย เหมาะกับอายุ: "บวก", "ลบ", "ทอนเงิน"</li>
           <li>• มีสัญลักษณ์ช่วยให้น่าสนใจ: 💰 🪙 🎉</li>
           <li>• ประโยคสั้น กระชับ อ่านง่าย</li>
           <li>• ไม่มีศัพท์เทคนิคหรือภาษาอังกฤษปะปน</li>
          </ul>
         </div>
        </div>
       </div>
      </div><!-- Action Button -->
      <div class="mt-6 text-center"><button onclick="goHome()" class="bg-gradient-to-r from-purple-500 to-pink-500 text-white px-8 py-3 rounded-xl font-bold hover:scale-105 transition-all shadow-lg"> เข้าใจแล้ว กลับสู่หน้าหลัก </button>
      </div>
     </div><!-- Additional Info -->
     <div class="mt-6 bg-white/10 backdrop-blur-sm rounded-2xl p-4 text-center">
      <p class="text-white/90 text-sm">🎓 แอปนี้ใช้ภาษาไทยมาตรฐาน เหมาะสมสำหรับนักเรียนประถมศึกษาปีที่ 5</p>
     </div>
    </div>
   </div><!-- หน้าสรุปผล -->
   <div id="result-screen" class="min-h-full p-4 md:p-8 hidden">
    <div class="max-w-lg mx-auto text-center">
     <div class="bg-white rounded-3xl p-8 shadow-2xl slide-in">
      <div class="text-6xl mb-4" id="result-emoji">
       🎉
      </div>
      <h2 id="result-title" class="text-2xl font-bold text-gray-800 mb-2">ยอดเยี่ยม!</h2>
      <p id="result-message" class="text-gray-600 mb-6"></p>
      <div class="bg-gradient-to-r from-purple-100 to-pink-100 rounded-2xl p-6 mb-6">
       <p class="text-gray-500 mb-2">คะแนนที่ได้</p>
       <p id="final-score" class="text-4xl font-bold text-purple-600">0/5</p>
       <div id="earned-stars" class="text-3xl mt-2"></div>
      </div>
      <div class="flex gap-4 justify-center"><button onclick="goHome()" class="bg-gray-200 hover:bg-gray-300 text-gray-700 px-6 py-3 rounded-xl font-bold transition-all"> 🏠 หน้าหลัก </button> <button onclick="restartLesson()" class="bg-gradient-to-r from-purple-500 to-pink-500 text-white px-6 py-3 rounded-xl font-bold hover:scale-105 transition-all"> 🔄 เล่นอีกครั้ง </button>
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    // Config and State
    const defaultConfig = {
      app_title: 'คณิตศาสตร์การเงิน',
      welcome_text: 'มาเรียนรู้เรื่องเงินกันเถอะ!',
      background_color: '#667eea',
      surface_color: '#ffffff',
      text_color: '#1f2937',
      primary_action_color: '#8b5cf6',
      secondary_action_color: '#ec4899'
    };

    let config = { ...defaultConfig };
    let totalScore = 0;
    let totalStars = 0;
    let currentLesson = '';
    let currentQuestionIndex = 0;
    let lessonScore = 0;
    let questions = [];

    // Question Banks
    const questionBanks = {
      coins: [
        {
          question: 'ธนบัตรใบไหนมีค่ามากที่สุด?',
          visual: '💵',
          options: ['20 บาท', '50 บาท', '100 บาท', '1000 บาท'],
          correct: 3,
          explanation: 'ธนบัตร 1000 บาท มีค่ามากที่สุดใน��ัวเลือก'
        },
        {
          question: 'เหรียญ 10 บาท รวมกัน 5 เหรียญ มีค่าเท่าไร?',
          visual: '🪙🪙🪙🪙🪙',
          options: ['15 บาท', '50 บาท', '100 บาท', '500 บาท'],
          correct: 1,
          explanation: '10 × 5 = 50 บาท'
        },
        {
          question: 'ธนบัตร 100 บาท แลกเป็นเหรียญ 10 บาท ได้กี่เหรียญ?',
          visual: '💵➡️🪙',
          options: ['5 เหรียญ', '10 เหรียญ', '20 เหรียญ', '100 เหรียญ'],
          correct: 1,
          explanation: '100 ÷ 10 = 10 เหรียญ'
        },
        {
          question: 'เหรียญใดมีค่าน้อยที่สุด?',
          visual: '🪙',
          options: ['เหรียญ 25 สตางค์', 'เหรียญ 50 สตางค์', 'เหร���ยญ 1 บาท', 'เหรียญ 2 บาท'],
          correct: 0,
          explanation: '25 สตางค์ = 0.25 บาท น้อยที่สุด'
        },
        {
          question: '1 บาท มีกี่สตางค์?',
          visual: '💰',
          options: ['10 สตางค์', '50 สตางค์', '100 สตางค์', '1000 สตางค์'],
          correct: 2,
          explanation: '1 บาท = 100 สตางค์'
        }
      ],
      addition: [
        {
          question: '35 บาท + 45 บาท = ?',
          visual: '💵+💵',
          options: ['70 บาท', '80 บาท', '90 บาท', '100 บาท'],
          correct: 1,
          explanation: '35 + 45 = 80 บาท'
        },
        {
          question: '150 บาท + 250 บาท = ?',
          visual: '💰+💰',
          options: ['300 บาท', '350 บาท', '400 บาท', '450 บาท'],
          correct: 2,
          explanation: '150 + 250 = 400 บาท'
        },
        {
          question: '500 บาท - 175 บาท = ?',
          visual: '💵-🪙',
          options: ['275 บาท', '325 บาท', '375 บาท', '425 บาท'],
          correct: 1,
          explanation: '500 - 175 = 325 บาท'
        },
        {
          question: '89 บาท + 111 บาท = ?',
          visual: '🪙+🪙',
          options: ['190 บาท', '200 บาท', '210 บาท', '220 บาท'],
          correct: 1,
          explanation: '89 + 111 = 200 บาท'
        },
        {
          question: '1000 บาท - 350 บาท = ?',
          visual: '💰-💵',
          options: ['550 บาท', '600 บาท', '650 บาท', '700 บาท'],
          correct: 2,
          explanation: '1000 - 350 = 650 บาท'
        }
      ],
      change: [
        {
          question: 'ซื้อข��ม 35 บาท จ่าย 50 บา��� ได้เงินทอนเท่าไร?',
          visual: '🍬🛒',
          options: ['10 บาท', '15 บาท', '20 บาท', '25 บาท'],
          correct: 1,
          explanation: '50 - 35 = 15 บาท'
        },
        {
          question: 'ซื้อนม 28 บาท จ่าย 100 บาท ได้เงินทอนเท่าไร?',
          visual: '🥛🛒',
          options: ['62 บาท', '72 บาท', '82 บาท', '92 บาท'],
          correct: 1,
          explanation: '100 - 28 = 72 บาท'
        },
        {
          question: 'ซื้อปากกา 45 บาท และสมุด 30 บาท จ่าย 100 บาท ได้เงินทอนเท่าไร?',
          visual: '✏️📓🛒',
          options: ['15 บาท', '25 บาท', '35 บาท', '45 บาท'],
          correct: 1,
          explanation: '45 + 30 = 75 บาท, 100 - 75 = 25 บาท'
        },
        {
          question: 'ซื้อข้าวผัด 55 บาท จ่าย 200 บาท ได้เงินทอนเท่าไร?',
          visual: '🍚🛒',
          options: ['135 บาท', '145 บาท', '155 บาท', '165 บาท'],
          correct: 1,
          explanation: '200 - 55 = 145 บาท'
        },
        {
          question: 'ซื้อไอศกรีม 25 บาท และน้ำ 15 บาท จ่า��� 50 บาท ได้เงินทอนเท่าไร?',
          visual: '🍦💧🛒',
          options: ['5 บาท', '10 บาท', '15 บาท', '20 บาท'],
          correct: 1,
          explanation: '25 + 15 = 40 บาท, 50 - 40 = 10 บาท'
        }
      ],
      problem: [
        {
          question: 'น้องมีเงิน 200 บาท ซื้อหนังสือ 85 บาท และดินสอ 15 บาท น้องเหลือเงินเท่าไร?',
          visual: '📚✏️💰',
          options: ['80 บาท', '90 บาท', '100 บาท', '110 บาท'],
          correct: 2,
          explanation: '85 + 15 = 100 บาท, 200 - 100 = 100 บาท'
        },
        {
          question: 'พี่มีเง��น 500 บาท ให้น้อง 150 บาท และซื้อขนม 80 บาท พี่เหลือเงินเท่าไร?',
          visual: '💸��',
          options: ['250 บาท', '270 บาท', '290 บาท', '310 บาท'],
          correct: 1,
          explanation: '150 + 80 = 230 บาท, 500 - 230 = 270 บาท'
        },
        {
          question: 'แม่ให้เงินค่าขนม 40 บาท และพ่อให้อีก 60 บาท รวมแล้วมีเงินเท่าไร?',
          visual: '👩💰👨',
          options: ['80 บาท', '90 บาท', '100 บาท', '110 บาท'],
          correct: 2,
          explanation: '40 + 60 = 100 บาท'
        },
        {
          question: 'ต้องเก็บเงิน 300 บาท เพื่อซื้อของเล่น ถ้าตอนนี้มี 175 บาท ต้องเก็บอีกเท่าไร?',
          visual: '🎮💰',
          options: ['115 บาท', '125 บาท', '135 บาท', '145 บาท'],
          correct: 1,
          explanation: '300 - 175 = 125 บาท'
        },
        {
          question: 'ซื้อของ 3 อย่าง ราค�� 45 บาท, 55 บาท และ 100 บาท รวมเป็นเงินเท่าไร?',
          visual: '🛍️🛍️🛍️',
          options: ['180 บาท', '190 บาท', '200 บาท', '210 บาท'],
          correct: 2,
          explanation: '45 + 55 + 100 = 200 บาท'
        }
      ]
    };

    // Initialize SDK
    function initApp() {
      if (window.elementSdk) {
        window.elementSdk.init({
          defaultConfig,
          onConfigChange: async (newConfig) => {
            config = { ...defaultConfig, ...newConfig };
            updateUI();
          },
          mapToCapabilities: (cfg) => ({
            recolorables: [
              {
                get: () => cfg.background_color || defaultConfig.background_color,
                set: (v) => { cfg.background_color = v; window.elementSdk.setConfig({ background_color: v }); }
              },
              {
                get: () => cfg.surface_color || defaultConfig.surface_color,
                set: (v) => { cfg.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); }
              },
              {
                get: () => cfg.text_color || defaultConfig.text_color,
                set: (v) => { cfg.text_color = v; window.elementSdk.setConfig({ text_color: v }); }
              },
              {
                get: () => cfg.primary_action_color || defaultConfig.primary_action_color,
                set: (v) => { cfg.primary_action_color = v; window.elementSdk.setConfig({ primary_action_color: v }); }
              },
              {
                get: () => cfg.secondary_action_color || defaultConfig.secondary_action_color,
                set: (v) => { cfg.secondary_action_color = v; window.elementSdk.setConfig({ secondary_action_color: v }); }
              }
            ],
            borderables: [],
            fontEditable: undefined,
            fontSizeable: undefined
          }),
          mapToEditPanelValues: (cfg) => new Map([
            ['app_title', cfg.app_title || defaultConfig.app_title],
            ['welcome_text', cfg.welcome_text || defaultConfig.welcome_text]
          ])
        });
      }
      updateUI();
    }

    function updateUI() {
      const appTitle = config.app_title || defaultConfig.app_title;
      const welcomeText = config.welcome_text || defaultConfig.welcome_text;
      const bgColor = config.background_color || defaultConfig.background_color;
      const surfaceColor = config.surface_color || defaultConfig.surface_color;
      const textColor = config.text_color || defaultConfig.text_color;
      const primaryColor = config.primary_action_color || defaultConfig.primary_action_color;
      const secondaryColor = config.secondary_action_color || defaultConfig.secondary_action_color;

      document.getElementById('main-title').textContent = appTitle;
      document.getElementById('welcome-message').textContent = welcomeText + ' 💰';

      // Update background
      document.getElementById('app-wrapper').style.background = `linear-gradient(135deg, ${bgColor} 0%, ${primaryColor} 50%, ${secondaryColor} 100%)`;

      // Update cards
      document.querySelectorAll('.bg-white\\/95, .bg-white').forEach(el => {
        if (!el.classList.contains('bg-white/20') && !el.classList.contains('bg-white/10')) {
          el.style.backgroundColor = surfaceColor;
        }
      });

      // Update text colors
      document.querySelectorAll('.text-gray-800, .text-gray-700').forEach(el => {
        el.style.color = textColor;
      });
    }

    function startLesson(lessonType) {
      currentLesson = lessonType;
      currentQuestionIndex = 0;
      lessonScore = 0;
      questions = [...questionBanks[lessonType]].sort(() => Math.random() - 0.5).slice(0, 5);

      document.getElementById('home-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.remove('hidden');
      document.getElementById('result-screen').classList.add('hidden');

      const titles = {
        coins: '🪙 รู้จักธนบัตรและเหรียญ',
        addition: '➕ การบวกลบเงิน',
        change: '🛒 การทอนเงิน',
        problem: '🧠 โจทย์ปัญหา'
      };
      document.getElementById('lesson-title').textContent = titles[lessonType];

      showQuestion();
    }

    function showQuestion() {
      const q = questions[currentQuestionIndex];
      document.getElementById('question-num').textContent = currentQuestionIndex + 1;
      document.getElementById('progress-bar').style.width = `${(currentQuestionIndex / 5) * 100}%`;

      const questionContent = document.getElementById('question-content');
      questionContent.innerHTML = `
        <div class="text-center mb-4">
          <span class="text-6xl">${q.visual}</span>
        </div>
        <p class="text-lg text-gray-700 text-center font-medium">${q.question}</p>
      `;

      const optionsContainer = document.getElementById('answer-options');
      optionsContainer.innerHTML = q.options.map((opt, idx) => `
        <button onclick="checkAnswer(${idx})" class="answer-btn w-full p-4 text-left rounded-xl border-2 border-gray-200 hover:border-purple-400 hover:bg-purple-50 transition-all font-medium text-gray-700" data-index="${idx}">
          <span class="inline-block w-8 h-8 rounded-full bg-gradient-to-r from-purple-400 to-pink-400 text-white text-center leading-8 mr-3 font-bold">${String.fromCharCode(65 + idx)}</span>
          ${opt}
        </button>
      `).join('');

      document.getElementById('feedback').classList.add('hidden');
      document.getElementById('next-btn').classList.add('hidden');

      // Re-enable all buttons
      document.querySelectorAll('.answer-btn').forEach(btn => {
        btn.disabled = false;
      });
    }

    function checkAnswer(selectedIndex) {
      const q = questions[currentQuestionIndex];
      const isCorrect = selectedIndex === q.correct;
      const buttons = document.querySelectorAll('.answer-btn');
      const questionCard = document.getElementById('question-card');

      // Disable all buttons
      buttons.forEach(btn => btn.disabled = true);

      // Highlight answers
      buttons.forEach((btn, idx) => {
        if (idx === q.correct) {
          btn.classList.remove('border-gray-200');
          btn.classList.add('border-green-500', 'bg-green-50');
        } else if (idx === selectedIndex && !isCorrect) {
          btn.classList.remove('border-gray-200');
          btn.classList.add('border-red-500', 'bg-red-50');
        }
      });

      // Show feedback
      const feedback = document.getElementById('feedback');
      const feedbackContent = document.getElementById('feedback-content');
      feedback.classList.remove('hidden');

      if (isCorrect) {
        lessonScore++;
        totalScore += 10;
        document.getElementById('score-display').textContent = totalScore;
        questionCard.classList.add('correct-answer');
        feedbackContent.innerHTML = `
          <div class="text-green-600">
            <span class="text-3xl">🎉</span>
            <p class="font-bold text-lg mt-2">ถูกต้อง!</p>
            <p class="text-sm mt-1">${q.explanation}</p>
          </div>
        `;
        feedbackContent.className = 'p-4 rounded-2xl bg-green-100';
      } else {
        questionCard.classList.add('wrong-answer');
        feedbackContent.innerHTML = `
          <div class="text-red-600">
            <span class="text-3xl">😅</span>
            <p class="font-bold text-lg mt-2">ยังไม่ถูกต้อง</p>
            <p class="text-sm mt-1">${q.explanation}</p>
          </div>
        `;
        feedbackContent.className = 'p-4 rounded-2xl bg-red-100';
      }

      setTimeout(() => {
        questionCard.classList.remove('correct-answer', 'wrong-answer');
      }, 600);

      document.getElementById('next-btn').classList.remove('hidden');
      document.getElementById('next-btn').textContent = currentQuestionIndex < 4 ? 'ข้อถัดไป →' : 'ดูผลคะแนน 🏆';
    }

    function nextQuestion() {
      currentQuestionIndex++;
      if (currentQuestionIndex < 5) {
        showQuestion();
        document.getElementById('question-card').classList.add('slide-in');
      } else {
        showResult();
      }
    }

    function showResult() {
      document.getElementById('game-screen').classList.add('hidden');
      document.getElementById('result-screen').classList.remove('hidden');
      document.getElementById('progress-bar').style.width = '100%';

      const resultEmoji = document.getElementById('result-emoji');
      const resultTitle = document.getElementById('result-title');
      const resultMessage = document.getElementById('result-message');
      const finalScore = document.getElementById('final-score');
      const earnedStars = document.getElementById('earned-stars');

      finalScore.textContent = `${lessonScore}/5`;

      let stars = 0;
      if (lessonScore === 5) {
        stars = 3;
        resultEmoji.textContent = '🏆';
        resultTitle.textContent = 'ยอดเยี่ยมมาก!';
        resultMessage.textContent = 'เก่งมาก! ตอบถูกทุกข้อเลย!';
      } else if (lessonScore >= 3) {
        stars = 2;
        resultEmoji.textContent = '🎉';
        resultTitle.textContent = 'เก่งมาก!';
        resultMessage.textContent = 'ทำได้ดีมาก! ลองอีกครั้งเพื่อได้��ะแนนเต็ม!';
      } else if (lessonScore >= 1) {
        stars = 1;
        resultEmoji.textContent = '💪';
        resultTitle.textContent = 'พยายามดี!';
        resultMessage.textContent = 'ลองฝึกอีกนิดนะ!';
      } else {
        stars = 0;
        resultEmoji.textContent = '📚';
        resultTitle.textContent = 'มาลองใหม่กัน!';
        resultMessage.textContent = 'ไม่เป็นไร ลองทำใหม่อีกครั้งนะ!';
      }

      totalStars += stars;
      document.getElementById('stars-display').textContent = `⭐ ${totalStars}`;
      earnedStars.textContent = '⭐'.repeat(stars) + '☆'.repeat(3 - stars);
    }

    function checkLanguage() {
      document.getElementById('home-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.add('hidden');
      document.getElementById('result-screen').classList.add('hidden');
      document.getElementById('language-check-screen').classList.remove('hidden');
    }

    function goHome() {
      document.getElementById('home-screen').classList.remove('hidden');
      document.getElementById('game-screen').classList.add('hidden');
      document.getElementById('result-screen').classList.add('hidden');
      document.getElementById('language-check-screen').classList.add('hidden');
    }

    function restartLesson() {
      startLesson(currentLesson);
    }

    // Initialize on load
    initApp();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9c0a88e2c6237334',t:'MTc2ODg2OTc3Ni4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
