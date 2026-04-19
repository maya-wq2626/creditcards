<!doctype html>
<html lang="en" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Card Type Challenge</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    * { font-family: 'Fredoka', sans-serif; }
    html, body { height: 100%; margin: 0; }

    .card-btn { transition: all 0.2s ease; cursor: pointer; }
    .card-btn:hover { transform: translateY(-6px) scale(1.03); box-shadow: 0 12px 30px rgba(0,0,0,0.18); }
    .card-btn:active { transform: translateY(-2px) scale(1.01); }

    .correct-flash { animation: correctPulse 0.6s ease; }
    @keyframes correctPulse {
      0% { transform: scale(1); }
      30% { transform: scale(1.08); }
      100% { transform: scale(1); }
    }

    .wrong-flash { animation: wrongShake 0.5s ease; }
    @keyframes wrongShake {
      0%, 100% { transform: translateX(0); }
      20% { transform: translateX(-12px); }
      40% { transform: translateX(12px); }
      60% { transform: translateX(-8px); }
      80% { transform: translateX(8px); }
    }

    .fade-in { animation: fadeIn 0.5s ease; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .progress-fill { transition: width 0.5s ease; }

    .debit-card {
      background: linear-gradient(135deg, #06b6d4, #0891b2, #0e7490);
    }
    .credit-card {
      background: linear-gradient(135deg, #f59e0b, #d97706, #b45309);
    }
    .prepaid-card {
      background: linear-gradient(135deg, #8b5cf6, #7c3aed, #6d28d9);
    }

    .card-chip {
      width: 36px; height: 28px;
      background: linear-gradient(135deg, #fde68a, #fbbf24);
      border-radius: 5px;
      border: 1px solid rgba(0,0,0,0.15);
    }

    .score-star { display: inline-block; animation: starPop 0.4s ease; }
    @keyframes starPop {
      0% { transform: scale(0); }
      60% { transform: scale(1.3); }
      100% { transform: scale(1); }
    }

    .results-bounce { animation: resultsBounce 0.8s ease; }
    @keyframes resultsBounce {
      0% { transform: scale(0.5); opacity: 0; }
      60% { transform: scale(1.05); }
      100% { transform: scale(1); opacity: 1; }
    }

    .tooltip-box {
      position: absolute; bottom: calc(100% + 10px); left: 50%; transform: translateX(-50%);
      background: #1e293b; color: #fff; padding: 10px 16px; border-radius: 12px;
      font-size: 15px; white-space: nowrap; pointer-events: none;
      opacity: 0; transition: opacity 0.25s;
      z-index: 50;
    }
    .tooltip-box::after {
      content: ''; position: absolute; top: 100%; left: 50%; transform: translateX(-50%);
      border: 8px solid transparent; border-top-color: #1e293b;
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app-wrapper" class="w-full h-full overflow-auto" style="background: linear-gradient(135deg, #fef3c7 0%, #fce7f3 35%, #ddd6fe 70%, #cffafe 100%);">
   <!-- START SCREEN -->
   <div id="start-screen" class="flex flex-col items-center justify-center min-h-full px-4 py-8 fade-in">
    <div class="text-center max-w-2xl">
     <div class="text-6xl mb-4">
      💳
     </div>
     <h1 id="main-title" class="text-4xl md:text-5xl font-bold mb-4" style="color: #7c3aed;">Card Type Challenge</h1>
     <p class="text-xl md:text-2xl mb-8" style="color: #4b5563;">Read each scenario and pick the <strong>best card type</strong>!</p>
     <div class="flex flex-wrap justify-center gap-4 mb-10">
      <div class="debit-card text-white rounded-2xl px-5 py-3 text-lg font-semibold shadow-lg flex items-center gap-2">
       <div class="card-chip" style="width:24px;height:18px;"></div> Debit Card
      </div>
      <div class="credit-card text-white rounded-2xl px-5 py-3 text-lg font-semibold shadow-lg flex items-center gap-2">
       <div class="card-chip" style="width:24px;height:18px;"></div> Credit Card
      </div>
      <div class="prepaid-card text-white rounded-2xl px-5 py-3 text-lg font-semibold shadow-lg flex items-center gap-2">
       <div class="card-chip" style="width:24px;height:18px;"></div> Prepaid Card
      </div>
     </div><button onclick="startGame()" class="bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-500 hover:to-orange-600 text-white text-2xl font-bold px-12 py-5 rounded-full shadow-xl transition-all hover:scale-105 active:scale-100"> 🚀 Let's Go! </button>
    </div>
   </div><!-- GAME SCREEN -->
   <div id="game-screen" class="hidden min-h-full px-4 py-6 flex flex-col items-center">
    <div class="w-full max-w-3xl">
     <!-- Header -->
     <div class="flex items-center justify-between mb-3">
      <span id="q-counter" class="text-lg font-bold px-4 py-2 rounded-full" style="background: #7c3aed; color: white;">1 / 10</span> <span id="score-display" class="text-lg font-bold px-4 py-2 rounded-full" style="background: #f59e0b; color: white;">⭐ 0</span>
     </div><!-- Progress Bar -->
     <div class="w-full h-4 rounded-full mb-6 overflow-hidden" style="background: #e2e8f0;">
      <div id="progress-bar" class="h-full rounded-full progress-fill" style="width: 0%; background: linear-gradient(90deg, #7c3aed, #f59e0b);"></div>
     </div><!-- Scenario Card -->
     <div id="scenario-card" class="bg-white rounded-3xl shadow-2xl p-6 md:p-8 mb-8 fade-in" style="border: 3px solid #7c3aed;">
      <div class="flex items-start gap-3 mb-2">
       <span id="scenario-emoji" class="text-4xl">🛒</span>
       <div>
        <p id="scenario-name" class="text-lg font-bold" style="color: #7c3aed;">Scenario 1</p>
        <p id="scenario-text" class="text-xl md:text-2xl font-medium leading-relaxed" style="color: #1e293b;"></p>
       </div>
      </div>
     </div><!-- Card Choices -->
     <p class="text-center text-xl font-bold mb-4" style="color: #4b5563;">👇 Pick the best card!</p>
     <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-6">
      <!-- Debit Card -->
      <div id="card-debit" class="card-btn relative" onclick="selectAnswer('debit')">
       <div class="debit-card rounded-2xl p-5 shadow-xl text-white" style="min-height: 170px;">
        <div class="flex justify-between items-start mb-4">
         <span class="text-sm font-semibold opacity-80 tracking-wider">DEBIT</span> <span class="text-2xl">🏦</span>
        </div>
        <div class="card-chip mb-4"></div>
        <div class="text-lg font-bold tracking-wider mb-1">
         •••• •••• •••• 1234
        </div>
        <div class="text-xs opacity-70">
         Linked to your bank
        </div>
       </div>
       <p class="text-center font-bold text-lg mt-3" style="color: #0891b2;">Debit Card</p>
       <div id="tip-debit" class="tooltip-box">
        Spends money from your bank account
       </div>
      </div><!-- Credit Card -->
      <div id="card-credit" class="card-btn relative" onclick="selectAnswer('credit')">
       <div class="credit-card rounded-2xl p-5 shadow-xl text-white" style="min-height: 170px;">
        <div class="flex justify-between items-start mb-4">
         <span class="text-sm font-semibold opacity-80 tracking-wider">CREDIT</span> <span class="text-2xl">💰</span>
        </div>
        <div class="card-chip mb-4"></div>
        <div class="text-lg font-bold tracking-wider mb-1">
         •••• •••• •••• 5678
        </div>
        <div class="text-xs opacity-70">
         Buy now, pay later
        </div>
       </div>
       <p class="text-center font-bold text-lg mt-3" style="color: #d97706;">Credit Card</p>
       <div id="tip-credit" class="tooltip-box">
        Borrow money to pay back later
       </div>
      </div><!-- Prepaid Card -->
      <div id="card-prepaid" class="card-btn relative" onclick="selectAnswer('prepaid')">
       <div class="prepaid-card rounded-2xl p-5 shadow-xl text-white" style="min-height: 170px;">
        <div class="flex justify-between items-start mb-4">
         <span class="text-sm font-semibold opacity-80 tracking-wider">PREPAID</span> <span class="text-2xl">🎁</span>
        </div>
        <div class="card-chip mb-4"></div>
        <div class="text-lg font-bold tracking-wider mb-1">
         •••• •••• •••• 9012
        </div>
        <div class="text-xs opacity-70">
         Pre-loaded with funds
        </div>
       </div>
       <p class="text-center font-bold text-lg mt-3" style="color: #7c3aed;">Prepaid Card</p>
       <div id="tip-prepaid" class="tooltip-box">
        Load money onto card first
       </div>
      </div>
     </div><!-- Feedback -->
     <div id="feedback-area" class="hidden text-center rounded-2xl p-5 mb-4 fade-in">
      <p id="feedback-text" class="text-2xl font-bold"></p>
      <p id="feedback-explain" class="text-lg mt-2 font-medium"></p>
     </div><!-- Next Button -->
     <div id="next-area" class="hidden text-center mb-8 fade-in">
      <button onclick="nextQuestion()" class="bg-gradient-to-r from-violet-500 to-purple-600 hover:from-violet-600 hover:to-purple-700 text-white text-xl font-bold px-10 py-4 rounded-full shadow-xl transition-all hover:scale-105"> Next ➡️ </button>
     </div>
    </div>
   </div><!-- RESULTS SCREEN -->
   <div id="results-screen" class="hidden min-h-full px-4 py-8 flex flex-col items-center justify-center">
    <div class="text-center max-w-2xl results-bounce">
     <div id="results-emoji" class="text-7xl mb-4">
      🏆
     </div>
     <h2 id="results-heading" class="text-4xl md:text-5xl font-bold mb-3" style="color: #7c3aed;">Amazing!</h2>
     <p id="results-score" class="text-2xl md:text-3xl font-semibold mb-2" style="color: #f59e0b;"></p>
     <div id="results-stars" class="text-4xl mb-6"></div>
     <p id="results-message" class="text-xl mb-8" style="color: #4b5563;"></p><!-- Stage 2 Challenge -->
     <div id="stage2-challenge" class="hidden text-center bg-gradient-to-r from-amber-100 to-orange-100 rounded-3xl shadow-xl p-6 mb-8" style="border: 3px solid #f59e0b;">
      <p class="text-2xl font-bold mb-2" style="color: #d97706;">🔥 Ready for Stage 2?</p>
      <p class="text-lg mb-4" style="color: #78350f;">You mastered the basics! Try 10 more challenging scenarios.</p><button onclick="playStage2()" class="bg-gradient-to-r from-orange-500 to-red-600 hover:from-orange-600 hover:to-red-700 text-white text-xl font-bold px-10 py-3 rounded-full shadow-lg transition-all hover:scale-105"> ⚡ Accept Challenge </button>
     </div><!-- Answer Review -->
     <div id="answer-review" class="text-left bg-white rounded-3xl shadow-xl p-6 mb-8 max-h-80 overflow-auto" style="border: 2px solid #e2e8f0;">
      <h3 class="text-xl font-bold mb-4" style="color: #7c3aed;">📋 Answer Key</h3>
      <div id="review-list"></div>
     </div><button onclick="restartGame()" class="bg-gradient-to-r from-amber-400 to-orange-500 hover:from-amber-500 hover:to-orange-600 text-white text-2xl font-bold px-12 py-5 rounded-full shadow-xl transition-all hover:scale-105"> 🔄 Play Again </button>
    </div>
   </div>
  </div>
  <script>
    const stage1Scenarios = [
      { name: "Alex", emoji: "🛒", text: "Alex does not have a bank account. They want to shop online and only spend the money they already have.", answer: "prepaid", explain: "A prepaid card doesn't need a bank account — you load money onto it and spend only what's there!" },
      { name: "Jordan", emoji: "🚗", text: "Jordan needs to fix their car today but does not have enough money. They will get paid next week.", answer: "credit", explain: "A credit card lets Jordan borrow money now and pay it back when they get paid!" },
      { name: "Taylor", emoji: "🥦", text: "Taylor has $75 in their bank account and wants to buy groceries without overspending.", answer: "debit", explain: "A debit card pulls directly from Taylor's bank account — they can only spend what they have!" },
      { name: "Dan", emoji: "🤑", text: "Dan receives weekly allowances but prefers using a card instead of cash.", answer: "prepaid", explain: "A prepaid card works like digital cash — load the allowance and spend it without a bank account!" },
      { name: "Ali", emoji: "⏰", text: "Ali is not good with deadlines and often forgets to pay bills on time.", answer: "debit", explain: "A debit card takes money immediately — no bills to remember or late fees to worry about!" },
      { name: "Maria", emoji: "✈️", text: "Maria is traveling and wants to control her spending by loading a set amount of money.", answer: "prepaid", explain: "A prepaid card is perfect for travel budgeting — load a fixed amount and that's your limit!" },
      { name: "Chris", emoji: "📈", text: "Chris wants to build their credit history for the future.", answer: "credit", explain: "Only credit cards help build credit history — using one responsibly shows lenders you're trustworthy!" },
      { name: "Sam", emoji: "😬", text: "Sam accidentally spends more money than they have in their bank account sometimes.", answer: "prepaid", explain: "A prepaid card prevents overspending — once the loaded money is gone, you can't spend more!" },
      { name: "Jamie", emoji: "💻", text: "Jamie wants to make an online purchase but does not want to risk going into debt.", answer: "debit", explain: "A debit card lets Jamie shop online using their own money — no borrowing, no debt!" },
      { name: "Riley", emoji: "💼", text: "Riley has a steady income and wants flexibility to buy now and pay later.", answer: "credit", explain: "A credit card gives Riley the flexibility to purchase now and pay when their paycheck comes!" }
    ];

    const stage2Scenarios = [
      { name: "Morgan", emoji: "🎓", text: "Morgan just started college and needs to build credit. They want to make small purchases and pay off the full balance each month.", answer: "credit", explain: "A credit card is ideal for building credit history when used responsibly. Paying in full monthly shows lenders you're trustworthy!" },
      { name: "Blake", emoji: "💳", text: "Blake wants to earn rewards and cashback on their everyday purchases, and they always pay their full balance.", answer: "credit", explain: "Credit cards offer rewards programs! Blake can earn cashback and points when they use it and pay it off completely." },
      { name: "Casey", emoji: "🏪", text: "Casey works part-time and receives paychecks every two weeks. They want to avoid overdraft fees if they miscalculate their balance.", answer: "debit", explain: "A debit card is safer if Casey might overspend. It only lets them use money they actually have!" },
      { name: "Drew", emoji: "🎮", text: "Drew is a teenager who receives birthday money as a gift and wants to make online game purchases but needs protection from fraud.", answer: "prepaid", explain: "A prepaid card offers fraud protection and limits Drew's spending to the loaded amount. Perfect for gaming and online purchases!" },
      { name: "Avery", emoji: "🛍️", text: "Avery just got a job and wants to build credit for buying a car in 2 years. They plan to use a card monthly and pay it back immediately.", answer: "credit", explain: "Building credit history is crucial for loans! A credit card used responsibly is the best way for Avery to establish this." },
      { name: "Phoenix", emoji: "⚠️", text: "Phoenix has struggled with debt before and wants to ensure they never spend more than they have. They're rebuilding their financial habits.", answer: "debit", explain: "A debit card is the safest choice for Phoenix—it physically prevents overspending and removes temptation to borrow." },
      { name: "Quinn", emoji: "🌍", text: "Quinn is backpacking through several countries and wants to travel with minimal cash but needs to limit spending in each location.", answer: "prepaid", explain: "A prepaid card is perfect for international travel! Quinn can load money per destination and avoid carrying large amounts of cash." },
      { name: "River", emoji: "🎁", text: "River's grandmother gave them $500 as a graduation gift. They want to spend it carefully over the next few months on school supplies.", answer: "prepaid", explain: "A prepaid card is perfect for managing a one-time gift! Once the $500 is spent, River can't overspend." },
      { name: "Sage", emoji: "💰", text: "Sage owns a small business and wants to separate personal spending from business expenses while building a strong credit score.", answer: "credit", explain: "A business or personal credit card helps Sage track expenses and build credit. Paying monthly demonstrates financial responsibility to lenders." },
      { name: "Dakota", emoji: "📱", text: "Dakota is a college student with no income yet and wants to make emergency purchases online without risking debt or overdrafts.", answer: "prepaid", explain: "A prepaid card lets Dakota shop safely with limited funds and no risk of debt or overdraft fees!" }
    ];

    let scenarios = stage1Scenarios;
    let currentStage = 1;

    let currentQ = 0;
    let score = 0;
    let answered = false;
    let userAnswers = [];

    function startGame() {
      document.getElementById('start-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.remove('hidden');
      document.getElementById('game-screen').classList.add('fade-in');
      currentQ = 0; score = 0; answered = false; userAnswers = [];
      showQuestion();
    }

    function showQuestion() {
      answered = false;
      const s = scenarios[currentQ];
      document.getElementById('q-counter').textContent = `${currentQ + 1} / ${scenarios.length}`;
      document.getElementById('score-display').textContent = `⭐ ${score}`;
      document.getElementById('progress-bar').style.width = `${(currentQ / scenarios.length) * 100}%`;
      document.getElementById('scenario-emoji').textContent = s.emoji;
      document.getElementById('scenario-name').textContent = `Scenario ${currentQ + 1}`;
      document.getElementById('scenario-text').textContent = s.text;
      document.getElementById('feedback-area').classList.add('hidden');
      document.getElementById('next-area').classList.add('hidden');

      // Reset card styles
      ['debit','credit','prepaid'].forEach(t => {
        const el = document.getElementById('card-' + t);
        el.style.opacity = '1';
        el.style.pointerEvents = 'auto';
        el.classList.remove('correct-flash','wrong-flash');
        el.querySelector('.rounded-2xl').style.outline = 'none';
      });

      const sc = document.getElementById('scenario-card');
      sc.classList.remove('fade-in');
      void sc.offsetWidth;
      sc.classList.add('fade-in');
    }

    function selectAnswer(choice) {
      if (answered) return;
      answered = true;
      const s = scenarios[currentQ];
      const correct = choice === s.answer;
      userAnswers.push({ scenario: currentQ, choice, correct });

      if (correct) {
        score++;
        document.getElementById('score-display').textContent = `⭐ ${score}`;
      }

      // Highlight cards
      ['debit','credit','prepaid'].forEach(t => {
        const el = document.getElementById('card-' + t);
        if (t === s.answer) {
          el.querySelector('.rounded-2xl').style.outline = '4px solid #22c55e';
          el.classList.add('correct-flash');
        } else if (t === choice && !correct) {
          el.querySelector('.rounded-2xl').style.outline = '4px solid #ef4444';
          el.classList.add('wrong-flash');
        } else {
          el.style.opacity = '0.4';
        }
        el.style.pointerEvents = 'none';
      });

      // Show feedback
      const fb = document.getElementById('feedback-area');
      fb.classList.remove('hidden', 'fade-in');
      void fb.offsetWidth;
      fb.classList.add('fade-in');
      fb.style.background = correct ? '#dcfce7' : '#fee2e2';
      fb.style.border = correct ? '2px solid #22c55e' : '2px solid #ef4444';
      document.getElementById('feedback-text').textContent = correct ? '✅ Correct!' : '❌ Not quite!';
      document.getElementById('feedback-text').style.color = correct ? '#16a34a' : '#dc2626';
      document.getElementById('feedback-explain').textContent = s.explain;
      document.getElementById('feedback-explain').style.color = '#374151';

      document.getElementById('next-area').classList.remove('hidden');
      document.getElementById('next-area').classList.add('fade-in');
    }

    function nextQuestion() {
      currentQ++;
      if (currentQ >= scenarios.length) {
        showResults();
      } else {
        showQuestion();
      }
    }

    function showResults() {
      document.getElementById('game-screen').classList.add('hidden');
      const rs = document.getElementById('results-screen');
      rs.classList.remove('hidden');

      document.getElementById('progress-bar').style.width = '100%';

      const pct = Math.round((score / scenarios.length) * 100);
      document.getElementById('results-score').textContent = `You got ${score} out of ${scenarios.length} correct! (${pct}%)`;

      let stars = '';
      const starCount = Math.max(1, Math.round(score / 2));
      for (let i = 0; i < starCount; i++) stars += '<span class="score-star" style="animation-delay:' + (i * 0.15) + 's">⭐</span>';
      document.getElementById('results-stars').innerHTML = stars;

      const stage2Button = document.getElementById('stage2-challenge');
      if (currentStage === 1 && pct >= 80) {
        stage2Button.classList.remove('hidden');
      } else {
        stage2Button.classList.add('hidden');
      }

      if (pct === 100) {
        document.getElementById('results-emoji').textContent = '🏆';
        document.getElementById('results-heading').textContent = 'Perfect Score!';
        document.getElementById('results-message').textContent = 'You\'re a financial card expert! 🎉';
      } else if (pct >= 70) {
        document.getElementById('results-emoji').textContent = '🌟';
        document.getElementById('results-heading').textContent = 'Great Job!';
        document.getElementById('results-message').textContent = 'You really know your cards! A few more to master.';
      } else if (pct >= 50) {
        document.getElementById('results-emoji').textContent = '👍';
        document.getElementById('results-heading').textContent = 'Good Effort!';
        document.getElementById('results-message').textContent = 'You\'re learning! Review the answer key and try again!';
      } else {
        document.getElementById('results-emoji').textContent = '💪';
        document.getElementById('results-heading').textContent = 'Keep Practicing!';
        document.getElementById('results-message').textContent = 'Check the answers below and give it another shot!';
      }

      // Build review
      const rl = document.getElementById('review-list');
      rl.innerHTML = '';
      const cardLabels = { debit: '🏦 Debit', credit: '💰 Credit', prepaid: '🎁 Prepaid' };
      scenarios.forEach((s, i) => {
        const ua = userAnswers[i];
        const isCorrect = ua && ua.correct;
        const div = document.createElement('div');
        div.className = 'mb-4 pb-4';
        div.style.borderBottom = '1px solid #e5e7eb';
        div.innerHTML = `
          <p class="font-bold text-base mb-1" style="color: ${isCorrect ? '#16a34a' : '#dc2626'};">
            ${isCorrect ? '✅' : '❌'} ${i + 1}. ${s.name}
          </p>
          <p class="text-sm mb-1" style="color: #6b7280;">${s.text}</p>
          <p class="text-base"><strong>Correct:</strong> ${cardLabels[s.answer]}${!isCorrect && ua ? ' &nbsp;|&nbsp; <strong>Your pick:</strong> ' + cardLabels[ua.choice] : ''}</p>
          <p class="text-sm italic" style="color: #7c3aed;">${s.explain}</p>
        `;
        rl.appendChild(div);
      });
    }

    function playStage2() {
      currentStage = 2;
      scenarios = stage2Scenarios;
      currentQ = 0;
      score = 0;
      answered = false;
      userAnswers = [];
      document.getElementById('results-screen').classList.add('hidden');
      document.getElementById('game-screen').classList.remove('hidden');
      document.getElementById('game-screen').classList.add('fade-in');
      showQuestion();
    }

    function restartGame() {
      currentStage = 1;
      scenarios = stage1Scenarios;
      currentQ = 0;
      score = 0;
      answered = false;
      userAnswers = [];
      document.getElementById('results-screen').classList.add('hidden');
      document.getElementById('start-screen').classList.remove('hidden');
    }

    // Element SDK
    const defaultConfig = {
      game_title: 'Card Type Challenge',
      background_color: '#fef3c7',
      surface_color: '#ffffff',
      text_color: '#1e293b',
      primary_action: '#7c3aed',
      secondary_action: '#f59e0b',
      font_family: 'Fredoka',
      font_size: 18
    };

    function applyConfig(config) {
      const title = config.game_title || defaultConfig.game_title;
      const bg = config.background_color || defaultConfig.background_color;
      const surface = config.surface_color || defaultConfig.surface_color;
      const text = config.text_color || defaultConfig.text_color;
      const primary = config.primary_action || defaultConfig.primary_action;
      const secondary = config.secondary_action || defaultConfig.secondary_action;
      const font = config.font_family || defaultConfig.font_family;
      const size = config.font_size || defaultConfig.font_size;

      document.getElementById('main-title').textContent = title;
      document.getElementById('main-title').style.color = primary;

      const wrapper = document.getElementById('app-wrapper');
      wrapper.style.background = `linear-gradient(135deg, ${bg} 0%, #fce7f3 35%, #ddd6fe 70%, #cffafe 100%)`;

      document.getElementById('scenario-card').style.borderColor = primary;
      document.getElementById('scenario-card').style.background = surface;
      document.getElementById('scenario-name').style.color = primary;
      document.getElementById('scenario-text').style.color = text;

      document.getElementById('q-counter').style.background = primary;
      document.getElementById('score-display').style.background = secondary;

      document.querySelectorAll('.card-btn p').forEach(p => p.style.color = text);

      document.body.style.fontFamily = `${font}, Fredoka, sans-serif`;
      document.getElementById('scenario-text').style.fontSize = `${size * 1.2}px`;
      document.getElementById('main-title').style.fontSize = `${size * 2.5}px`;
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange: async (config) => applyConfig(config),
        mapToCapabilities: (config) => ({
          recolorables: [
            { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
            { get: () => config.surface_color || defaultConfig.surface_color, set: (v) => { config.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); } },
            { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
            { get: () => config.primary_action || defaultConfig.primary_action, set: (v) => { config.primary_action = v; window.elementSdk.setConfig({ primary_action: v }); } },
            { get: () => config.secondary_action || defaultConfig.secondary_action, set: (v) => { config.secondary_action = v; window.elementSdk.setConfig({ secondary_action: v }); } }
          ],
          borderables: [],
          fontEditable: { get: () => config.font_family || defaultConfig.font_family, set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); } },
          fontSizeable: { get: () => config.font_size || defaultConfig.font_size, set: (v) => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); } }
        }),
        mapToEditPanelValues: (config) => new Map([
          ["game_title", config.game_title || defaultConfig.game_title]
        ])
      });
    }

    lucide.createIcons();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9eee985a8096d908',t:'MTc3NjYyOTg3MS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
