<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aesthetic Blueprint — Gym, Meal &amp; Calendar Planner</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Anton (bold condensed display) & Inter (clean UI) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Anton&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            bg: '#1C1E21',
            surface: '#27292E',
            surface2: '#2F3238',
            border: '#34373E',
            accent: '#FF7A1A',
            'accent-hover': '#FF9240',
            text: '#F4F4F2',
            muted: '#A0A4AB',
            teal: '#2DD4BF',
            danger: '#F87171',
          },
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Anton', 'sans-serif'],
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #1C1E21;
      color: #F4F4F2;
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    .font-display {
      font-family: 'Anton', sans-serif;
      letter-spacing: 0.02em;
    }
    .orange-glow {
      box-shadow: 0 0 22px rgba(255, 122, 26, 0.35);
    }
    .orange-glow-sm {
      box-shadow: 0 0 14px rgba(255, 122, 26, 0.28);
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    /* Smooth custom checkbox */
    .ab-checkbox {
      appearance: none;
      -webkit-appearance: none;
      width: 24px;
      height: 24px;
      min-width: 24px;
      border-radius: 8px;
      border: 2px solid #454952;
      background: #1C1E21;
      cursor: pointer;
      display: grid;
      place-content: center;
      transition: all 0.15s ease;
    }
    .ab-checkbox:hover { border-color: #FF7A1A; }
    .ab-checkbox:checked {
      background: #FF7A1A;
      border-color: #FF7A1A;
    }
    .ab-checkbox:checked::after {
      content: "";
      width: 6px;
      height: 11px;
      border: solid #1C1E21;
      border-width: 0 2.5px 2.5px 0;
      transform: rotate(45deg) translate(-1px, -1px);
    }
    @keyframes fadeInScale {
      from { opacity: 0; transform: scale(0.96) translateY(6px); }
      to { opacity: 1; transform: scale(1) translateY(0); }
    }
    .modal-panel { animation: fadeInScale 0.18s ease-out forwards; }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-accent/30 selection:text-text">

  <!-- ==================== STICKY TOP NAVIGATION ==================== -->
  <header class="sticky top-0 z-40 bg-bg/95 backdrop-blur-md border-b border-border">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- Brand Wordmark -->
      <button onclick="navigate('home')" class="flex items-center gap-1 text-left tracking-wide">
        <span class="font-display uppercase text-xl sm:text-2xl text-text">AESTHETIC</span>
        <span class="font-display uppercase text-xl sm:text-2xl text-accent">BLUEPRINT</span>
      </button>

      <!-- Rounded Pill Navigation Tabs -->
      <nav class="flex items-center gap-1 bg-surface p-1 rounded-full border border-border overflow-x-auto no-scrollbar">
        <button data-nav="home" onclick="navigate('home')" class="nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold transition-all">Home</button>
        <button data-nav="workouts" onclick="navigate('workouts')" class="nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold transition-all">Workouts</button>
        <button data-nav="meals" onclick="navigate('meals')" class="nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold transition-all">Meals</button>
        <button data-nav="calendar" onclick="navigate('calendar')" class="nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold transition-all">Calendar</button>
      </nav>
    </div>
  </header>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ==================== PAGE 1: HOME ==================== -->
    <section id="page-home" class="space-y-8">
      <!-- Hero Banner -->
      <div class="relative overflow-hidden rounded-2xl border border-border bg-[#0F1114] min-h-[360px] sm:min-h-[430px] flex items-center">
        <!-- Athlete Photo framed on the right -->
        <img
          src="https://images.unsplash.com/photo-1581009146145-b5ef050c2e1e?auto=format&fit=crop&w=1600&q=90"
          alt="Lean aesthetic male athlete in a black tank top curling a heavy dumbbell in a dark gym"
          class="absolute inset-y-0 right-0 w-full sm:w-[72%] h-full object-cover object-right object-top opacity-90 contrast-110 brightness-90"
          onerror="this.src='https://placehold.co/1400x500/0F1114/FF7A1A?text=Aesthetic+Blueprint'"
        />
        <!-- Subtle warm orange/amber rim glow on the right edge -->
        <div class="absolute inset-0 bg-[radial-gradient(ellipse_at_92%_45%,rgba(255,122,26,0.28),transparent_52%)] pointer-events-none"></div>
        <!-- Strong left-to-right dark gradient so headline sits in clean shadow -->
        <div class="absolute inset-0 bg-gradient-to-r from-[#0F1114] via-[#0F1114]/90 via-40% to-transparent pointer-events-none"></div>
        <!-- Subtle bottom vignette -->
        <div class="absolute inset-0 bg-gradient-to-t from-[#0F1114]/85 via-transparent to-[#0F1114]/30 pointer-events-none"></div>

        <div class="relative z-10 p-6 sm:p-10 md:p-12 max-w-xl">
          <p class="text-[11px] sm:text-xs font-bold uppercase tracking-[0.2em] text-accent mb-3">
            GYM &amp; MEAL PLANNER
          </p>
          <h1 class="font-display uppercase text-4xl sm:text-6xl leading-[0.98] text-text mb-4">
            BUILD IT LEAN.<br />
            <span class="text-accent">BUILD IT SHARP.</span>
          </h1>
          <p class="text-muted text-sm sm:text-base mb-7 max-w-md leading-relaxed">
            Five training days, two rest days and a meal plan that feeds the work. One week at a time.
          </p>
          <div class="flex flex-wrap gap-3">
            <button onclick="navigate('workouts')" class="px-6 py-3 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm transition-all orange-glow active:scale-[0.98]">
              Open workouts →
            </button>
            <button onclick="navigate('meals')" class="px-6 py-3 rounded-full bg-surface/70 hover:bg-surface text-text border border-border font-semibold text-sm transition-all active:scale-[0.98]">
              See meal plan
            </button>
          </div>
        </div>
      </div>

      <!-- My Training Week -->
      <div>
        <div class="flex items-center justify-between mb-4">
          <div>
            <h2 class="font-display uppercase text-2xl sm:text-3xl text-text">My Training Week</h2>
            <p class="text-xs sm:text-sm text-muted">Tap any day to jump directly into its workout</p>
          </div>
          <span id="home-week-summary" class="text-xs font-bold px-3 py-1 rounded-full bg-surface border border-border text-accent">0/0 done</span>
        </div>
        <div id="home-training-grid" class="grid grid-cols-2 sm:grid-cols-4 lg:grid-cols-7 gap-3"></div>
      </div>

      <!-- Bottom Home Grid: What I Eat Today + Mini Calendar Snapshot -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <!-- What I Eat Today -->
        <div class="lg:col-span-2 bg-surface border border-border rounded-2xl p-5 sm:p-6">
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
            <div>
              <div class="flex items-center gap-2">
                <h2 class="font-display uppercase text-2xl text-text">What I Eat Today</h2>
                <span id="home-meal-day-badge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-accent/15 text-accent border border-accent/30">Day 1</span>
              </div>
              <p id="home-meal-stats" class="text-xs sm:text-sm text-muted mt-1">0 kcal • 0g protein eaten</p>
            </div>
            <button onclick="navigate('meals')" class="self-start sm:self-auto px-4 py-2 rounded-full bg-surface2 hover:bg-[#363940] border border-border text-xs sm:text-sm font-semibold text-accent transition-colors">
              Full meal plan →
            </button>
          </div>
          <div id="home-meals-list" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
        </div>

        <!-- Mini Calendar Snapshot -->
        <div class="bg-surface border border-border rounded-2xl p-5 sm:p-6 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h2 class="font-display uppercase text-2xl text-text">Calendar</h2>
              <span id="home-cal-month" class="text-xs font-semibold text-muted">January 2027</span>
            </div>
            <div class="grid grid-cols-2 gap-3 mb-4">
              <div class="bg-bg border border-border rounded-xl p-3">
                <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Workouts</p>
                <p id="home-cal-workouts" class="font-display text-2xl text-accent mt-0.5">0</p>
              </div>
              <div class="bg-bg border border-border rounded-xl p-3">
                <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Streak</p>
                <p id="home-cal-streak" class="font-display text-2xl text-teal mt-0.5">0d</p>
              </div>
            </div>
            <p class="text-xs text-muted mb-2 font-semibold uppercase tracking-wider">Last 7 Days</p>
            <div id="home-cal-strip" class="grid grid-cols-7 gap-1.5 mb-5"></div>
          </div>
          <button onclick="navigate('calendar')" class="w-full py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm transition-all orange-glow-sm">
            Open Calendar →
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== PAGE 2: WORKOUTS ==================== -->
    <section id="page-workouts" class="hidden space-y-6">
      <div>
        <h1 class="font-display uppercase text-4xl sm:text-5xl text-text">WORKOUTS</h1>
        <p class="text-muted text-sm sm:text-base mt-1">Tick each exercise as you finish it.</p>
      </div>

      <!-- Day 1 to Day 7 Pills -->
      <div class="flex gap-2.5 overflow-x-auto no-scrollbar pb-1" id="workout-day-pills"></div>

      <!-- Progress & Controls -->
      <div class="bg-surface border border-border rounded-2xl p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
        <div class="flex-1">
          <div class="flex items-center gap-3 flex-wrap">
            <h2 id="workout-day-title" class="font-display uppercase text-2xl text-text">Day 1 — Upper A</h2>
            <span id="workout-progress-text" class="text-xs font-bold px-2.5 py-1 rounded-full bg-accent/15 text-accent border border-accent/30">0 of 0 done</span>
          </div>
          <div class="mt-3 w-full max-w-md h-2.5 rounded-full bg-bg border border-border overflow-hidden">
            <div id="workout-progress-bar" class="h-full bg-accent rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
        </div>
        <div class="flex flex-wrap gap-2.5">
          <button onclick="openExerciseModal()" class="px-4 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm transition-all orange-glow-sm">
            + Add exercise
          </button>
          <button onclick="confirmStartNewWeek()" class="px-4 py-2.5 rounded-full bg-surface2 hover:bg-[#363940] border border-border text-text font-semibold text-sm transition-all">
            Start new week
          </button>
        </div>
      </div>

      <!-- Exercise Cards -->
      <div id="workout-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </section>

    <!-- ==================== PAGE 3: MEALS ==================== -->
    <section id="page-meals" class="hidden space-y-6">
      <div>
        <h1 class="font-display uppercase text-4xl sm:text-5xl text-text">MEALS</h1>
        <p class="text-muted text-sm sm:text-base mt-1">High-protein daily plan using simple, Bangladesh-friendly foods.</p>
      </div>

      <!-- Day 1 to Day 7 Pills -->
      <div class="flex gap-2.5 overflow-x-auto no-scrollbar pb-1" id="meal-day-pills"></div>

      <!-- Daily Totals Dashboard -->
      <div class="bg-surface border border-border rounded-2xl p-5 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h2 id="meal-day-title" class="font-display uppercase text-2xl text-text">Day 1 Meal Plan</h2>
            <p class="text-xs text-muted">Consumed vs. planned daily totals. Check off meals as you eat.</p>
          </div>
          <button onclick="openRecipeModal()" class="self-start sm:self-auto px-4 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm transition-all orange-glow-sm">
            + Add recipe
          </button>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-3">
          <div class="bg-bg border border-border rounded-xl p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-muted font-semibold">Calories</p>
            <p class="mt-1 text-xl font-bold text-text"><span id="tot-cal-eaten">0</span> <span class="text-xs font-medium text-muted">/ <span id="tot-cal-plan">0</span></span></p>
            <div class="mt-2 h-1.5 rounded-full bg-surface overflow-hidden"><div id="bar-cal" class="h-full bg-accent rounded-full transition-all" style="width:0%"></div></div>
          </div>
          <div class="bg-bg border border-border rounded-xl p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-muted font-semibold">Protein</p>
            <p class="mt-1 text-xl font-bold text-text"><span id="tot-pro-eaten">0</span>g <span class="text-xs font-medium text-muted">/ <span id="tot-pro-plan">0</span>g</span></p>
            <div class="mt-2 h-1.5 rounded-full bg-surface overflow-hidden"><div id="bar-pro" class="h-full bg-teal rounded-full transition-all" style="width:0%"></div></div>
          </div>
          <div class="bg-bg border border-border rounded-xl p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-muted font-semibold">Carbs</p>
            <p class="mt-1 text-xl font-bold text-text"><span id="tot-carb-eaten">0</span>g <span class="text-xs font-medium text-muted">/ <span id="tot-carb-plan">0</span>g</span></p>
            <div class="mt-2 h-1.5 rounded-full bg-surface overflow-hidden"><div id="bar-carb" class="h-full bg-sky-400 rounded-full transition-all" style="width:0%"></div></div>
          </div>
          <div class="bg-bg border border-border rounded-xl p-3.5">
            <p class="text-[11px] uppercase tracking-wider text-muted font-semibold">Fat</p>
            <p class="mt-1 text-xl font-bold text-text"><span id="tot-fat-eaten">0</span>g <span class="text-xs font-medium text-muted">/ <span id="tot-fat-plan">0</span>g</span></p>
            <div class="mt-2 h-1.5 rounded-full bg-surface overflow-hidden"><div id="bar-fat" class="h-full bg-amber-400 rounded-full transition-all" style="width:0%"></div></div>
          </div>
          <div class="col-span-2 sm:col-span-1 bg-bg border border-border rounded-xl p-3.5 flex flex-col justify-between">
            <p class="text-[11px] uppercase tracking-wider text-muted font-semibold">Water</p>
            <div class="flex items-center justify-between gap-2 mt-1">
              <button onclick="adjustWater(-0.25)" class="w-8 h-8 rounded-lg bg-surface border border-border hover:border-teal text-text font-bold text-lg flex items-center justify-center">−</button>
              <span class="text-lg font-bold text-teal"><span id="tot-water">0.00</span>L</span>
              <button onclick="adjustWater(0.25)" class="w-8 h-8 rounded-lg bg-surface border border-border hover:border-teal text-text font-bold text-lg flex items-center justify-center">+</button>
            </div>
          </div>
        </div>
      </div>

      <!-- Meals Grid -->
      <div id="meal-cards-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4"></div>
    </section>

    <!-- ==================== PAGE 4: CALENDAR ==================== -->
    <section id="page-calendar" class="hidden space-y-5">
      <!-- Minimal Top Row: Heading + Month Switcher -->
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <h1 class="font-display uppercase text-4xl sm:text-5xl text-text leading-none">CALENDAR</h1>
          <p class="text-muted text-xs sm:text-sm mt-1.5">Starts Fri, Jan 1, 2027 as Day 1 — Upper A.</p>
        </div>
        <div class="flex items-center gap-2 self-start sm:self-auto bg-surface border border-border rounded-full p-1">
          <button onclick="changeCalendarMonth(-1)" aria-label="Previous month" class="w-9 h-9 rounded-full hover:bg-surface2 text-text flex items-center justify-center font-bold transition-colors">&lt;</button>
          <span id="cal-month-heading" class="font-display uppercase text-lg sm:text-xl text-text min-w-[110px] text-center tracking-wide">JAN 2027</span>
          <button onclick="changeCalendarMonth(1)" aria-label="Next month" class="w-9 h-9 rounded-full hover:bg-surface2 text-text flex items-center justify-center font-bold transition-colors">&gt;</button>
        </div>
      </div>

      <!-- Sleek 4-Stat Strip -->
      <div class="bg-surface border border-border rounded-2xl p-3 sm:p-4 grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-0 sm:divide-x sm:divide-border">
        <div class="px-3 text-center">
          <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Streak</p>
          <p id="cal-stat-streak" class="font-display text-2xl sm:text-3xl text-accent mt-0.5">0d</p>
        </div>
        <div class="px-3 text-center">
          <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Workouts</p>
          <p id="cal-stat-workouts" class="font-display text-2xl sm:text-3xl text-text mt-0.5">0</p>
        </div>
        <div class="px-3 text-center">
          <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Meal Days</p>
          <p id="cal-stat-meals" class="font-display text-2xl sm:text-3xl text-teal mt-0.5">0</p>
        </div>
        <div class="px-3 text-center">
          <p class="text-[10px] uppercase tracking-wider text-muted font-semibold">Avg Weight</p>
          <p id="cal-stat-avg-weight" class="font-display text-2xl sm:text-3xl text-text mt-0.5">--</p>
        </div>
      </div>

      <!-- Clean Monthly Grid -->
      <div class="bg-surface border border-border rounded-2xl p-3.5 sm:p-6">
        <!-- Weekday Header -->
        <div class="grid grid-cols-7 gap-1.5 sm:gap-2 mb-2 text-center text-[10px] sm:text-xs uppercase font-bold text-muted">
          <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
        </div>

        <!-- Dates Grid -->
        <div id="calendar-days-grid" class="grid grid-cols-7 gap-1.5 sm:gap-2"></div>

        <!-- Minimal Legend -->
        <div class="flex flex-wrap items-center justify-center sm:justify-start gap-5 mt-4 pt-3.5 border-t border-border text-[11px] sm:text-xs text-muted">
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-accent"></span> Workout Done</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-teal"></span> Meals Hit</span>
          <span class="flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded border border-accent"></span> Selected</span>
        </div>
      </div>

      <!-- Compact Drawer Directly Below Calendar -->
      <div class="bg-surface border border-border rounded-2xl p-4 sm:p-5 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2">
          <div>
            <p class="text-[10px] font-bold uppercase tracking-[0.18em] text-accent">Selected Day</p>
            <h2 id="drawer-title" class="font-display uppercase text-2xl sm:text-3xl text-text leading-tight mt-0.5">FRI, JAN 1 — DAY 1 (UPPER A)</h2>
          </div>
          <span id="drawer-saved-toast" class="hidden self-start sm:self-auto px-3 py-1 rounded-full bg-teal/15 text-teal text-xs font-semibold">Saved ✓</span>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
          <!-- Big Tap-Friendly Toggle: Workout Done -->
          <button
            id="drawer-btn-workout"
            onclick="toggleDrawerFlag('workoutDone')"
            class="flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border font-bold text-sm transition-all active:scale-[0.98]"
          >
            <span class="flex items-center gap-2.5">
              <span id="drawer-workout-dot" class="w-2.5 h-2.5 rounded-full"></span>
              Workout Done
            </span>
            <span id="drawer-workout-state" class="text-xs uppercase tracking-wider">Off</span>
          </button>

          <!-- Big Tap-Friendly Toggle: Meals Hit -->
          <button
            id="drawer-btn-meal"
            onclick="toggleDrawerFlag('mealDone')"
            class="flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border font-bold text-sm transition-all active:scale-[0.98]"
          >
            <span class="flex items-center gap-2.5">
              <span id="drawer-meal-dot" class="w-2.5 h-2.5 rounded-full"></span>
              Meals Hit
            </span>
            <span id="drawer-meal-state" class="text-xs uppercase tracking-wider">Off</span>
          </button>

          <!-- Compact Weight Input -->
          <div class="flex items-center justify-between gap-3 px-4 py-2.5 rounded-xl bg-bg border border-border focus-within:border-accent transition-colors">
            <label for="drawer-weight" class="text-xs font-bold uppercase tracking-wider text-muted shrink-0">Weight</label>
            <div class="flex items-center gap-1.5 flex-1 justify-end">
              <input
                id="drawer-weight"
                type="number"
                step="0.1"
                min="0"
                placeholder="--"
                onchange="saveDrawerWeight()"
                class="w-20 bg-transparent text-right text-text font-bold text-base focus:outline-none"
              />
              <span class="text-xs font-semibold text-muted">kg</span>
            </div>
          </div>
        </div>

        <!-- Quick Action Buttons -->
        <div class="flex flex-wrap gap-2.5 pt-1">
          <button id="drawer-jump-workout" class="flex-1 sm:flex-none px-5 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm transition-all orange-glow-sm active:scale-[0.98]">
            Open Workout →
          </button>
          <button id="drawer-jump-meal" class="flex-1 sm:flex-none px-5 py-2.5 rounded-full bg-surface2 hover:bg-[#363940] border border-border text-text font-semibold text-sm transition-all active:scale-[0.98]">
            Open Meals →
          </button>
        </div>
      </div>
    </section>
  </main>

  <footer class="border-t border-border py-6 text-center text-xs text-muted">
    Aesthetic Blueprint • Personal Gym, Meal &amp; Calendar Planner • Saved locally in your browser
  </footer>

  <!-- ==================== MODALS ==================== -->

  <!-- 1. Confirmation Modal -->
  <div id="confirm-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="modal-panel w-full max-w-sm bg-surface border border-border rounded-2xl p-6 shadow-2xl">
      <div class="w-11 h-11 rounded-xl bg-danger/15 border border-danger/30 text-danger flex items-center justify-center mb-4">
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v4m0 4h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z"/></svg>
      </div>
      <h3 id="confirm-title" class="font-display uppercase text-xl text-text mb-2">Confirm action</h3>
      <p id="confirm-message" class="text-sm text-muted mb-6">Are you sure you want to proceed?</p>
      <div class="flex justify-end gap-2.5">
        <button onclick="closeConfirmModal()" class="px-4 py-2 rounded-full bg-surface2 border border-border text-sm font-semibold text-text">Cancel</button>
        <button id="confirm-ok-btn" class="px-4 py-2 rounded-full bg-danger hover:bg-red-500 text-sm font-bold text-[#1C1E21]">Delete</button>
      </div>
    </div>
  </div>

  <!-- 2. Exercise Add/Edit Modal -->
  <div id="exercise-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="modal-panel w-full max-w-md bg-surface border border-border rounded-2xl p-6 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <h3 id="exercise-modal-title" class="font-display uppercase text-2xl text-text">Add Exercise</h3>
        <button onclick="closeExerciseModal()" class="text-muted hover:text-text text-2xl leading-none">&times;</button>
      </div>
      <form id="exercise-form" onsubmit="saveExercise(event)" class="space-y-4">
        <input type="hidden" id="ex-id" />
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Exercise Name</label>
          <input id="ex-name" required placeholder="e.g., Incline Dumbbell Press" class="w-full px-3.5 py-2.5 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
        </div>
        <div class="grid grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Sets</label>
            <input id="ex-sets" required placeholder="4" class="w-full px-3.5 py-2.5 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Reps</label>
            <input id="ex-reps" required placeholder="8–10" class="w-full px-3.5 py-2.5 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Rest Time</label>
            <input id="ex-rest" required placeholder="90s" class="w-full px-3.5 py-2.5 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Form Tips</label>
          <textarea id="ex-tips" rows="3" placeholder="Keep shoulder blades retracted, control the eccentric..." class="w-full px-3.5 py-2.5 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent"></textarea>
        </div>
        <div class="flex justify-end gap-2.5 pt-2">
          <button type="button" onclick="closeExerciseModal()" class="px-4 py-2.5 rounded-full bg-surface2 border border-border text-sm font-semibold text-text">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm">Save Exercise</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 3. View Recipe Pop-up Modal -->
  <div id="view-recipe-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="modal-panel w-full max-w-lg max-h-[90vh] overflow-y-auto bg-surface border border-border rounded-2xl shadow-2xl">
      <div class="relative h-48 bg-surface2 overflow-hidden">
        <img id="vr-photo" src="" alt="Recipe" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/600x350/27292E/FF7A1A?text=Healthy+Meal'" />
        <div class="absolute inset-0 bg-gradient-to-t from-surface via-transparent to-black/40"></div>
        <button onclick="closeViewRecipeModal()" class="absolute top-3 right-3 w-9 h-9 rounded-full bg-black/60 hover:bg-black text-text flex items-center justify-center text-xl">&times;</button>
        <div class="absolute bottom-3 left-5 right-5 flex items-center justify-between gap-2">
          <span id="vr-slot" class="px-2.5 py-1 rounded-full bg-accent text-[#1C1E21] text-xs font-bold">Lunch</span>
          <span id="vr-prep" class="px-2.5 py-1 rounded-full bg-bg/85 border border-border text-text text-xs font-semibold">⏱ 20 min</span>
        </div>
      </div>
      <div class="p-5 sm:p-6 space-y-5">
        <div>
          <h3 id="vr-name" class="font-display uppercase text-2xl text-text">Recipe Name</h3>
          <div class="grid grid-cols-4 gap-2 mt-3 text-center">
            <div class="bg-bg border border-border rounded-xl p-2"><div class="text-[10px] uppercase text-muted">Calories</div><div id="vr-cal" class="text-sm font-bold text-text">0</div></div>
            <div class="bg-bg border border-border rounded-xl p-2"><div class="text-[10px] uppercase text-muted">Protein</div><div id="vr-pro" class="text-sm font-bold text-teal">0g</div></div>
            <div class="bg-bg border border-border rounded-xl p-2"><div class="text-[10px] uppercase text-muted">Carbs</div><div id="vr-carb" class="text-sm font-bold text-sky-400">0g</div></div>
            <div class="bg-bg border border-border rounded-xl p-2"><div class="text-[10px] uppercase text-muted">Fat</div><div id="vr-fat" class="text-sm font-bold text-amber-400">0g</div></div>
          </div>
        </div>
        <div>
          <h4 class="text-xs font-bold text-text uppercase tracking-wider mb-2.5">Ingredients Checklist</h4>
          <ul id="vr-ingredients" class="space-y-2"></ul>
        </div>
        <div>
          <h4 class="text-xs font-bold text-text uppercase tracking-wider mb-2.5">Preparation Steps</h4>
          <ol id="vr-steps" class="space-y-2.5 text-sm text-muted list-decimal list-inside"></ol>
        </div>
        <div class="pt-2 flex justify-end">
          <button onclick="closeViewRecipeModal()" class="px-5 py-2.5 rounded-full bg-surface2 border border-border text-sm font-semibold text-text">Close</button>
        </div>
      </div>
    </div>
  </div>

  <!-- 4. Add/Edit Recipe Modal -->
  <div id="recipe-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="modal-panel w-full max-w-lg max-h-[92vh] overflow-y-auto bg-surface border border-border rounded-2xl p-6 shadow-2xl">
      <div class="flex items-center justify-between mb-4">
        <h3 id="recipe-modal-title" class="font-display uppercase text-2xl text-text">Add Recipe</h3>
        <button onclick="closeRecipeModal()" class="text-muted hover:text-text text-2xl leading-none">&times;</button>
      </div>
      <form id="recipe-form" onsubmit="saveRecipe(event)" class="space-y-3.5">
        <input type="hidden" id="rec-id" />
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Recipe Name</label>
            <input id="rec-name" required placeholder="Chicken & Red Rice Bowl" class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Meal Slot</label>
            <select id="rec-slot" class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent">
              <option>Pre-workout</option>
              <option>Post-workout</option>
              <option>Morning snack</option>
              <option>Lunch</option>
              <option>Evening snack</option>
              <option>Dinner</option>
            </select>
          </div>
        </div>
        <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Calories</label>
            <input id="rec-cal" type="number" min="0" required class="w-full px-3 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Protein (g)</label>
            <input id="rec-pro" type="number" min="0" required class="w-full px-3 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Carbs (g)</label>
            <input id="rec-carb" type="number" min="0" required class="w-full px-3 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Fat (g)</label>
            <input id="rec-fat" type="number" min="0" required class="w-full px-3 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Prep Time</label>
            <input id="rec-prep" required placeholder="15 min" class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Photo URL (optional)</label>
            <input id="rec-photo" placeholder="https://images.unsplash.com/..." class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Ingredients (one per line)</label>
          <textarea id="rec-ingredients" rows="3" required placeholder="150g chicken breast&#10;1 cup cooked red rice&#10;1 cucumber" class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent"></textarea>
        </div>
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Steps (one per line)</label>
          <textarea id="rec-steps" rows="3" required placeholder="Season chicken with turmeric and salt.&#10;Pan sear 4 min each side.&#10;Serve with rice and salad." class="w-full px-3.5 py-2 rounded-xl bg-bg border border-border text-text text-sm focus:outline-none focus:border-accent"></textarea>
        </div>
        <div class="flex justify-end gap-2.5 pt-2">
          <button type="button" onclick="closeRecipeModal()" class="px-4 py-2.5 rounded-full bg-surface2 border border-border text-sm font-semibold text-text">Cancel</button>
          <button type="submit" class="px-5 py-2.5 rounded-full bg-accent hover:bg-accent-hover text-[#1C1E21] font-bold text-sm">Save Recipe</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== APPLICATION SCRIPT ==================== -->
  <script>
    const STORAGE_KEY = 'aesthetic_blueprint_state_v4';
    const TODAY_KEY = '2027-01-01';
    const CYCLE_START_KEY = '2027-01-01'; // Fri, Jan 1, 2027 = Day 1 (Upper A)
    const MONTHS = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
    const SHORT_MONTHS = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'];
    const SHORT_DAYS = ['SUN', 'MON', 'TUE', 'WED', 'THU', 'FRI', 'SAT'];

    const DAY_LABELS = {
      1: 'Upper A',
      2: 'Lower A',
      3: 'Rest',
      4: 'Cardio & Core',
      5: 'Upper B',
      6: 'Lower B',
      7: 'Rest'
    };

    const SHORT_SPLIT_LABELS = {
      1: 'Upper A',
      2: 'Lower A',
      3: 'Rest',
      4: 'Cardio',
      5: 'Upper B',
      6: 'Lower B',
      7: 'Rest'
    };

    const MEAL_PHOTOS = {
      oats: 'https://images.unsplash.com/photo-1517673400267-0251440c45dc?auto=format&fit=crop&w=600&q=70',
      eggs: 'https://images.unsplash.com/photo-1525351484163-7529414344d8?auto=format&fit=crop&w=600&q=70',
      chicken: 'https://images.unsplash.com/photo-1546069901-ba9599a7e63c?auto=format&fit=crop&w=600&q=70',
      fish: 'https://images.unsplash.com/photo-1467003909585-2f8a72700288?auto=format&fit=crop&w=600&q=70',
      banana: 'https://images.unsplash.com/photo-1571771894821-ce9b6c11b08e?auto=format&fit=crop&w=600&q=70',
      yogurt: 'https://images.unsplash.com/photo-1488477181946-6428a0291777?auto=format&fit=crop&w=600&q=70',
      snack: 'https://images.unsplash.com/photo-1505253716362-afaea1d3d1af?auto=format&fit=crop&w=600&q=70'
    };

    function createDefaultMealsForDay(day) {
      const variants = [
        { pre: 'Banana & Black Coffee', post: '4 Boiled Eggs (3 whites, 1 whole) & Oats', ms: 'Chola (Chickpeas) & Cucumber Salad', lunch: 'Grilled Chicken Breast & Red Rice', es: 'Tok Doi (Sour Curd) with Muri', din: 'Rui Fish Jhol & Spinach (Shaak)' },
        { pre: 'Sweet Potato & Green Tea', post: 'Oats with Egg Whites & Banana', ms: 'Roasted Peanuts & Guava', lunch: 'Tilapia Fish Fry, Masoor Dal & Rice', es: 'Boiled Egg Chaat with Tomato', din: 'Chicken Stir-Fry & Mixed Veggies' },
        { pre: 'Apple & Peanut Butter Toast', post: 'Scrambled Eggs (4) with Spinach', ms: 'Tok Doi & Sliced Banana', lunch: 'Chicken Curry (Light Oil) & Red Rice', es: 'Boiled Chola with Lemon & Onion', din: 'Baked Pangas Fish & Cucumber Salad' },
        { pre: 'Banana & Oats Energy Cup', post: 'Egg Omelette with Onion & Green Chili', ms: 'Muri, Peanuts & Tomato Mix', lunch: 'Rui Fish Curry, Dal & 1 Cup Brown Rice', es: 'Tok Doi with Chia/Flax Seeds', din: 'Grilled Chicken Salad with Sweet Potato' },
        { pre: 'Dates (2) & Black Coffee', post: '4 Boiled Eggs & 2 Brown Bread Slices', ms: 'Cucumber, Carrot & Chola Bowl', lunch: 'Chicken Breast Bhuna & Red Rice', es: 'Peanut Butter on Banana Slices', din: 'Tilapia Fish Stew & Boiled Broccoli/Shaak' },
        { pre: 'Sweet Potato Slices & Tea', post: 'Oats Porridge with 3 Boiled Egg Whites', ms: 'Sour Curd (Tok Doi) & Papaya', lunch: 'Rui Fish, Masoor Dal & Steamed Rice', es: 'Roasted Chola & Black Salt', din: 'Chicken Tikka Pan-Sear & Salad' },
        { pre: 'Banana & Handful of Peanuts', post: '3 Eggs Scramble & Tomato Toast', ms: 'Guava/Seasonal Fruit & Tok Doi', lunch: 'Lean Chicken Soup with Red Rice', es: 'Muri & Boiled Egg Whites', din: 'Pangas/Tilapia Grill & Spinach Shaak' }
      ];
      const v = variants[(day - 1) % variants.length];
      return [
        {
          id: `d${day}-m1`, slot: 'Pre-workout', name: v.pre,
          cal: 210, pro: 5, carb: 42, fat: 3, prep: '5 min', photo: MEAL_PHOTOS.banana, checked: false,
          ingredients: ['1 medium ripe banana (Sagor kala)', '1 cup black coffee or green tea', 'Optional: 1/2 tsp peanut butter'],
          steps: ['Brew black coffee or green tea with no sugar.', 'Eat the banana 30 minutes before training.', 'Drink 300ml water before heading to the gym.'],
          ingChecked: {}
        },
        {
          id: `d${day}-m2`, slot: 'Post-workout', name: v.post,
          cal: 390, pro: 28, carb: 46, fat: 9, prep: '10 min', photo: MEAL_PHOTOS.eggs, checked: false,
          ingredients: ['4 eggs (2 whole + 2 whites)', '50g rolled oats', 'Pinch of salt & black pepper', '1/2 green chili (optional)'],
          steps: ['Boil or scramble eggs with minimal oil.', 'Cook oats in hot water for 3–4 minutes.', 'Serve together for fast post-workout recovery.'],
          ingChecked: {}
        },
        {
          id: `d${day}-m3`, slot: 'Morning snack', name: v.ms,
          cal: 260, pro: 12, carb: 36, fat: 7, prep: '8 min', photo: MEAL_PHOTOS.snack, checked: false,
          ingredients: ['1 cup boiled chola (chickpeas)', '1/2 cucumber diced', '1/2 tomato & onion chopped', 'Lemon juice & bit lobon (black salt)'],
          steps: ['Combine boiled chola with diced veggies.', 'Squeeze fresh lemon juice and season with bit lobon.', 'Toss well and serve.'],
          ingChecked: {}
        },
        {
          id: `d${day}-m4`, slot: 'Lunch', name: v.lunch,
          cal: 560, pro: 44, carb: 62, fat: 12, prep: '25 min', photo: MEAL_PHOTOS.chicken, checked: false,
          ingredients: ['160g chicken breast or fish', '1 cup cooked red/brown rice', '1/2 cup thin masoor dal', 'Turmeric, cumin, garlic & 1 tsp mustard oil'],
          steps: ['Marinate protein with turmeric, garlic paste, cumin, and salt.', 'Pan-sear or light-simmer using 1 tsp oil.', 'Serve hot alongside red rice, dal, and cucumber salad.'],
          ingChecked: {}
        },
        {
          id: `d${day}-m5`, slot: 'Evening snack', name: v.es,
          cal: 240, pro: 14, carb: 28, fat: 8, prep: '5 min', photo: MEAL_PHOTOS.yogurt, checked: false,
          ingredients: ['150g tok doi (sour curd)', '1 cup muri (puffed rice) or 2 boiled egg whites', 'Roasted cumin powder & pinch of salt'],
          steps: ['Whisk tok doi with roasted cumin and salt.', 'Top with muri right before eating so it stays crunchy.', 'Enjoy as a refreshing evening snack.'],
          ingChecked: {}
        },
        {
          id: `d${day}-m6`, slot: 'Dinner', name: v.din,
          cal: 460, pro: 42, carb: 24, fat: 18, prep: '20 min', photo: MEAL_PHOTOS.fish, checked: false,
          ingredients: ['180g rui/tilapia/pangas fish or chicken breast', '2 cups spinach (palong shaak) or mixed veggies', '1 tsp olive or mustard oil', 'Garlic, turmeric & green chili'],
          steps: ['Lightly sear fish/chicken with turmeric and salt.', 'Sauté garlic and green chili, then wilt spinach.', 'Keep dinner lower in carbs for lean recovery.'],
          ingChecked: {}
        }
      ];
    }

    function createDefaultState() {
      return {
        currentPage: 'home',
        selectedDay: 1,
        calYear: 2027,
        calMonth: 0, // January (0-indexed)
        selectedDateKey: TODAY_KEY,
        calendarLogs: {
          '2027-01-01': { workoutDone: false, mealDone: false, weight: '' }
        },
        water: { 1: 2.5, 2: 2.0, 3: 2.0, 4: 1.5, 5: 0, 6: 0, 7: 0 },
        workouts: {
          1: [
            { id: 'w1-1', name: 'Incline Dumbbell Press', sets: '4', reps: '8–10', rest: '90s', tips: 'Set bench to 30°. Keep shoulder blades pinned back and lower slowly.', done: false },
            { id: 'w1-2', name: 'Pull-Ups / Lat Pulldown', sets: '4', reps: '8–12', rest: '90s', tips: 'Lead with your chest and pull elbows down to your sides.', done: false },
            { id: 'w1-3', name: 'Overhead Dumbbell Press', sets: '3', reps: '10', rest: '90s', tips: 'Brace your core; avoid arching your lower back.', done: false },
            { id: 'w1-4', name: 'Seated Cable Row', sets: '3', reps: '10–12', rest: '75s', tips: 'Squeeze your mid-back for 1 full second on every rep.', done: false },
            { id: 'w1-5', name: 'Lateral Raises', sets: '3', reps: '12–15', rest: '60s', tips: 'Slight bend in elbows; raise to shoulder height with zero momentum.', done: false },
            { id: 'w1-6', name: 'Tricep Rope Pushdown', sets: '3', reps: '12–15', rest: '60s', tips: 'Keep elbows locked to your ribs and flare the rope at the bottom.', done: false }
          ],
          2: [
            { id: 'w2-1', name: 'Barbell Squat', sets: '4', reps: '6–8', rest: '120s', tips: 'Chest up, knees tracking over toes, descend to parallel or below.', done: false },
            { id: 'w2-2', name: 'Romanian Deadlift', sets: '4', reps: '8–10', rest: '90s', tips: 'Hinge hips back keeping the bar close to your shins.', done: false },
            { id: 'w2-3', name: 'Walking Lunges', sets: '3', reps: '12 / leg', rest: '75s', tips: 'Take controlled strides and drive up through your front heel.', done: false },
            { id: 'w2-4', name: 'Leg Curl', sets: '3', reps: '12–15', rest: '60s', tips: 'Control the return phase; avoid letting hips lift.', done: false },
            { id: 'w2-5', name: 'Standing Calf Raises', sets: '4', reps: '12–15', rest: '45s', tips: 'Pause 1 second at bottom stretch and top squeeze.', done: false }
          ],
          3: [
            { id: 'w3-1', name: 'Light 20–30 min walk', sets: '1', reps: '20–30m', rest: '—', tips: 'Easy outdoor pace to boost recovery and blood flow.', done: false },
            { id: 'w3-2', name: 'Full-body mobility stretching', sets: '1', reps: '15 min', rest: '—', tips: 'Focus on hips, hamstrings, shoulders, and thoracic spine.', done: false }
          ],
          4: [
            { id: 'w4-1', name: 'Brisk Incline Treadmill Walk', sets: '1', reps: '25 min', rest: '—', tips: 'Incline 8–10%, speed 4.5–5.5 km/h. Avoid holding handrails.', done: false },
            { id: 'w4-2', name: 'Hanging Leg Raises', sets: '3', reps: '12–15', rest: '60s', tips: 'Curl pelvis up at the top rather than swinging legs.', done: false },
            { id: 'w4-3', name: 'Cable Crunches', sets: '3', reps: '15', rest: '60s', tips: 'Flex your spine downward; keep hips still.', done: false },
            { id: 'w4-4', name: 'Plank Holds', sets: '3', reps: '45–60s', rest: '45s', tips: 'Squeeze glutes and abs hard; maintain a straight line.', done: false },
            { id: 'w4-5', name: 'Russian Twists', sets: '3', reps: '20 total', rest: '45s', tips: 'Rotate from your ribcage with controlled tempo.', done: false }
          ],
          5: [
            { id: 'w5-1', name: 'Flat Barbell Bench Press', sets: '4', reps: '6–8', rest: '120s', tips: 'Touch mid-chest gently, press up and slightly back.', done: false },
            { id: 'w5-2', name: 'Chest-Supported Row', sets: '4', reps: '10', rest: '90s', tips: 'Drive elbows back and keep neck neutral.', done: false },
            { id: 'w5-3', name: 'Dumbbell Shoulder Press', sets: '3', reps: '10', rest: '90s', tips: 'Full range of motion; tap lightly at the top.', done: false },
            { id: 'w5-4', name: 'Cable Flyes', sets: '3', reps: '12–15', rest: '60s', tips: 'Hug-a-tree motion; hold peak squeeze across chest.', done: false },
            { id: 'w5-5', name: 'Face Pulls', sets: '3', reps: '15', rest: '60s', tips: 'Pull rope to forehead level and externally rotate.', done: false },
            { id: 'w5-6', name: 'Incline Dumbbell Curls', sets: '3', reps: '10–12', rest: '60s', tips: 'Keep elbows back behind torso for maximum bicep stretch.', done: false }
          ],
          6: [
            { id: 'w6-1', name: 'Leg Press', sets: '4', reps: '10–12', rest: '90s', tips: 'Lower until thighs reach ~90° without lifting lower back.', done: false },
            { id: 'w6-2', name: 'Hip Thrusts', sets: '4', reps: '10', rest: '90s', tips: 'Tuck chin slightly and lock out glutes hard at the top.', done: false },
            { id: 'w6-3', name: 'Bulgarian Split Squats', sets: '3', reps: '10 / leg', rest: '75s', tips: 'Slight forward lean targets glutes more; control balance.', done: false },
            { id: 'w6-4', name: 'Leg Extensions', sets: '3', reps: '12–15', rest: '60s', tips: 'Pause 1 second at full extension to isolate quads.', done: false },
            { id: 'w6-5', name: 'Seated Calf Raises', sets: '4', reps: '15', rest: '45s', tips: 'Full stretch at the bottom of every rep.', done: false }
          ],
          7: [
            { id: 'w7-1', name: 'Recovery walk', sets: '1', reps: '20–30m', rest: '—', tips: 'Relaxed outdoor walk to clear fatigue before Monday.', done: false },
            { id: 'w7-2', name: 'Hip flexor & thoracic stretching', sets: '1', reps: '15 min', rest: '—', tips: 'Deep breaths; hold each stretch for 30–45 seconds.', done: false }
          ]
        },
        meals: {
          1: createDefaultMealsForDay(1),
          2: createDefaultMealsForDay(2),
          3: createDefaultMealsForDay(3),
          4: createDefaultMealsForDay(4),
          5: createDefaultMealsForDay(5),
          6: createDefaultMealsForDay(6),
          7: createDefaultMealsForDay(7)
        }
      };
    }

    let state = loadState();

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return createDefaultState();
        const parsed = JSON.parse(raw);
        return { ...createDefaultState(), ...parsed };
      } catch (e) {
        return createDefaultState();
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        console.error('Could not save state:', e);
      }
    }

    /* ==================== DATE HELPERS ==================== */
    function formatDateKey(y, m, d) {
      return `${y}-${String(m + 1).padStart(2, '0')}-${String(d).padStart(2, '0')}`;
    }

    function parseDateKey(key) {
      const [y, m, d] = key.split('-').map(Number);
      return new Date(y, m - 1, d);
    }

    function getSplitDayForDateKey(key) {
      const start = parseDateKey(CYCLE_START_KEY);
      const dt = parseDateKey(key);
      // Use UTC midnight difference to avoid DST drift
      const utcStart = Date.UTC(start.getFullYear(), start.getMonth(), start.getDate());
      const utcTarget = Date.UTC(dt.getFullYear(), dt.getMonth(), dt.getDate());
      const diffDays = Math.round((utcTarget - utcStart) / 86400000);
      return (((diffDays % 7) + 7) % 7) + 1; // Jan 1, 2027 -> Day 1 (Upper A)
    }

    function calculateStreak() {
      let streak = 0;
      const cur = parseDateKey(TODAY_KEY);
      for (let i = 0; i < 60; i++) {
        const k = formatDateKey(cur.getFullYear(), cur.getMonth(), cur.getDate());
        const log = state.calendarLogs[k];
        if (log && (log.workoutDone || log.mealDone)) {
          streak++;
        } else if (i > 0) {
          break;
        }
        cur.setDate(cur.getDate() - 1);
      }
      return streak;
    }

    /* ==================== NAVIGATION ==================== */
    function navigate(page, day) {
      state.currentPage = page;
      if (day) state.selectedDay = day;
      saveState();

      ['home', 'workouts', 'meals', 'calendar'].forEach(p => {
        document.getElementById(`page-${p}`).classList.toggle('hidden', p !== page);
      });
      document.querySelectorAll('.nav-btn').forEach(btn => {
        const isActive = btn.dataset.nav === page;
        btn.className = isActive
          ? 'nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-bold bg-accent text-[#1C1E21] orange-glow-sm transition-all'
          : 'nav-btn px-3 sm:px-4 py-1.5 rounded-full text-xs sm:text-sm font-semibold text-muted hover:text-text transition-all';
      });

      if (page === 'home') renderHome();
      if (page === 'workouts') renderWorkouts();
      if (page === 'meals') renderMeals();
      if (page === 'calendar') renderCalendar();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function selectDay(day, context) {
      state.selectedDay = day;
      saveState();
      if (context === 'workouts') renderWorkouts();
      if (context === 'meals') renderMeals();
    }

    function renderDayPills(containerId, context) {
      const container = document.getElementById(containerId);
      container.innerHTML = '';
      for (let d = 1; d <= 7; d++) {
        const active = d === state.selectedDay;
        const btn = document.createElement('button');
        btn.onclick = () => selectDay(d, context);
        btn.className = active
          ? 'shrink-0 w-[68px] sm:w-[76px] py-2.5 rounded-2xl bg-accent text-[#1C1E21] orange-glow flex flex-col items-center justify-center transition-all'
          : 'shrink-0 w-[68px] sm:w-[76px] py-2.5 rounded-2xl bg-surface border border-border text-text hover:border-accent/60 flex flex-col items-center justify-center transition-all';
        btn.innerHTML = `
          <span class="text-[10px] font-bold uppercase tracking-wider ${active ? 'text-[#1C1E21]/80' : 'text-muted'}">DAY</span>
          <span class="font-display text-2xl leading-none mt-0.5">${d}</span>
        `;
        container.appendChild(btn);
      }
    }

    /* ==================== RENDER: HOME ==================== */
    function renderHome() {
      const grid = document.getElementById('home-training-grid');
      grid.innerHTML = '';
      let totalDone = 0, totalAll = 0;

      for (let d = 1; d <= 7; d++) {
        const list = state.workouts[d] || [];
        const done = list.filter(x => x.done).length;
        const pct = list.length ? Math.round((done / list.length) * 100) : 0;
        totalDone += done;
        totalAll += list.length;

        const isSelected = d === state.selectedDay;
        const card = document.createElement('button');
        card.onclick = () => navigate('workouts', d);
        card.className = `text-left p-4 rounded-2xl border transition-all hover:border-accent group ${
          isSelected ? 'bg-surface2 border-accent' : 'bg-surface border-border'
        }`;
        card.innerHTML = `
          <div class="flex items-center justify-between mb-2">
            <span class="text-[11px] font-bold uppercase tracking-wider ${isSelected ? 'text-accent' : 'text-muted'}">Day ${d}</span>
            <span class="text-[10px] font-semibold px-1.5 py-0.5 rounded-md ${done === list.length && list.length > 0 ? 'bg-accent/20 text-accent' : 'bg-bg text-muted'}">${done}/${list.length}</span>
          </div>
          <p class="font-bold text-sm text-text group-hover:text-accent transition-colors leading-snug mb-3">${DAY_LABELS[d]}</p>
          <div class="h-1.5 w-full rounded-full bg-bg overflow-hidden">
            <div class="h-full bg-accent rounded-full transition-all" style="width:${pct}%"></div>
          </div>
        `;
        grid.appendChild(card);
      }
      document.getElementById('home-week-summary').textContent = `${totalDone}/${totalAll} done`;

      // What I eat today
      const d = state.selectedDay;
      const meals = state.meals[d] || [];
      const eatenCal = meals.filter(m => m.checked).reduce((s, m) => s + Number(m.cal || 0), 0);
      const eatenPro = meals.filter(m => m.checked).reduce((s, m) => s + Number(m.pro || 0), 0);
      const planCal = meals.reduce((s, m) => s + Number(m.cal || 0), 0);
      const planPro = meals.reduce((s, m) => s + Number(m.pro || 0), 0);

      document.getElementById('home-meal-day-badge').textContent = `Day ${d}`;
      document.getElementById('home-meal-stats').textContent = `${eatenCal} / ${planCal} kcal • ${eatenPro}g / ${planPro}g protein eaten`;

      const mealsList = document.getElementById('home-meals-list');
      mealsList.innerHTML = '';
      meals.forEach(m => {
        const div = document.createElement('div');
        div.className = `flex items-center gap-3 p-3 rounded-xl border transition-all ${m.checked ? 'bg-bg/60 border-border opacity-70' : 'bg-bg border-border'}`;
        div.innerHTML = `
          <input type="checkbox" class="ab-checkbox" ${m.checked ? 'checked' : ''} onchange="toggleMealCheck('${m.id}', 'home')" />
          <div class="min-w-0 flex-1">
            <span class="text-[10px] font-bold uppercase tracking-wider text-accent block">${m.slot}</span>
            <p class="text-sm font-semibold text-text truncate ${m.checked ? 'line-through text-muted' : ''}">${m.name}</p>
            <p class="text-xs text-muted">${m.cal} kcal • ${m.pro}g P</p>
          </div>
        `;
        mealsList.appendChild(div);
      });

      // Mini Calendar Snapshot
      const ymPrefix = `${state.calYear}-${String(state.calMonth + 1).padStart(2, '0')}-`;
      let monthWorkouts = 0;
      Object.entries(state.calendarLogs).forEach(([k, v]) => {
        if (k.startsWith(ymPrefix) && v.workoutDone) monthWorkouts++;
      });
      document.getElementById('home-cal-month').textContent = `${MONTHS[state.calMonth]} ${state.calYear}`;
      document.getElementById('home-cal-workouts').textContent = monthWorkouts;
      document.getElementById('home-cal-streak').textContent = `${calculateStreak()}d`;

      const strip = document.getElementById('home-cal-strip');
      strip.innerHTML = '';
      const end = parseDateKey(TODAY_KEY);
      for (let i = 6; i >= 0; i--) {
        const dt = new Date(end);
        dt.setDate(end.getDate() - i);
        const key = formatDateKey(dt.getFullYear(), dt.getMonth(), dt.getDate());
        const log = state.calendarLogs[key] || {};
        const el = document.createElement('button');
        el.onclick = () => {
          state.selectedDateKey = key;
          state.calYear = dt.getFullYear();
          state.calMonth = dt.getMonth();
          navigate('calendar');
        };
        el.className = `py-2 rounded-xl border text-center flex flex-col items-center gap-1 transition-all ${key === TODAY_KEY ? 'bg-surface2 border-accent' : 'bg-bg border-border hover:border-accent/60'}`;
        el.innerHTML = `
          <span class="text-[11px] font-bold text-text">${dt.getDate()}</span>
          <span class="flex gap-1">
            <span class="w-1.5 h-1.5 rounded-full ${log.workoutDone ? 'bg-accent' : 'bg-border'}"></span>
            <span class="w-1.5 h-1.5 rounded-full ${log.mealDone ? 'bg-teal' : 'bg-border'}"></span>
          </span>
        `;
        strip.appendChild(el);
      }
    }

    /* ==================== RENDER: WORKOUTS ==================== */
    function renderWorkouts() {
      renderDayPills('workout-day-pills', 'workouts');
      const d = state.selectedDay;
      const list = state.workouts[d] || [];
      const done = list.filter(x => x.done).length;
      const pct = list.length ? Math.round((done / list.length) * 100) : 0;

      document.getElementById('workout-day-title').textContent = `Day ${d} — ${DAY_LABELS[d]}`;
      document.getElementById('workout-progress-text').textContent = `${done} of ${list.length} done`;
      document.getElementById('workout-progress-bar').style.width = `${pct}%`;

      const container = document.getElementById('workout-list');
      container.innerHTML = '';

      if (list.length === 0) {
        container.innerHTML = `<div class="col-span-full bg-surface border border-dashed border-border rounded-2xl p-10 text-center text-muted text-sm">No exercises added for Day ${d} yet. Click <strong>+ Add exercise</strong> to start.</div>`;
        return;
      }

      list.forEach(ex => {
        const card = document.createElement('div');
        card.className = `p-5 rounded-2xl border transition-all flex gap-4 ${ex.done ? 'bg-bg/60 border-border opacity-65' : 'bg-surface border-border hover:border-accent/50'}`;
        card.innerHTML = `
          <div class="pt-0.5">
            <input type="checkbox" class="ab-checkbox" ${ex.done ? 'checked' : ''} onchange="toggleExercise('${ex.id}')" aria-label="Mark ${ex.name} complete" />
          </div>
          <div class="flex-1 min-w-0">
            <div class="flex items-start justify-between gap-2">
              <h3 class="font-bold text-base sm:text-lg text-text leading-snug ${ex.done ? 'line-through text-muted' : ''}">${ex.name}</h3>
              <div class="flex items-center gap-1 shrink-0">
                <button onclick="openExerciseModal('${ex.id}')" title="Edit" class="p-1.5 rounded-lg text-muted hover:text-text hover:bg-surface2 transition-colors">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
                </button>
                <button onclick="confirmDeleteExercise('${ex.id}')" title="Delete" class="p-1.5 rounded-lg text-muted hover:text-danger hover:bg-danger/10 transition-colors">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                </button>
              </div>
            </div>
            <div class="flex flex-wrap gap-2 mt-2.5">
              <span class="px-2.5 py-1 rounded-lg bg-bg border border-border text-xs font-semibold text-text">${ex.sets} sets</span>
              <span class="px-2.5 py-1 rounded-lg bg-accent/15 border border-accent/30 text-xs font-semibold text-accent">${ex.reps} reps</span>
              <span class="px-2.5 py-1 rounded-lg bg-bg border border-border text-xs font-semibold text-muted">Rest: ${ex.rest}</span>
            </div>
            ${ex.tips ? `<p class="text-xs sm:text-sm text-muted mt-3 leading-relaxed">${ex.tips}</p>` : ''}
          </div>
        `;
        container.appendChild(card);
      });
    }

    function toggleExercise(id) {
      const ex = (state.workouts[state.selectedDay] || []).find(e => e.id === id);
      if (ex) {
        ex.done = !ex.done;
        saveState();
        renderWorkouts();
      }
    }

    function openExerciseModal(id = null) {
      const modal = document.getElementById('exercise-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.getElementById('exercise-form').reset();
      document.getElementById('ex-id').value = id || '';
      if (id) {
        const ex = (state.workouts[state.selectedDay] || []).find(e => e.id === id);
        if (ex) {
          document.getElementById('exercise-modal-title').textContent = 'Edit Exercise';
          document.getElementById('ex-name').value = ex.name;
          document.getElementById('ex-sets').value = ex.sets;
          document.getElementById('ex-reps').value = ex.reps;
          document.getElementById('ex-rest').value = ex.rest;
          document.getElementById('ex-tips').value = ex.tips || '';
        }
      } else {
        document.getElementById('exercise-modal-title').textContent = 'Add Exercise';
      }
    }

    function closeExerciseModal() {
      const modal = document.getElementById('exercise-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function saveExercise(e) {
      e.preventDefault();
      const id = document.getElementById('ex-id').value;
      const payload = {
        name: document.getElementById('ex-name').value.trim(),
        sets: document.getElementById('ex-sets').value.trim(),
        reps: document.getElementById('ex-reps').value.trim(),
        rest: document.getElementById('ex-rest').value.trim(),
        tips: document.getElementById('ex-tips').value.trim()
      };
      const list = state.workouts[state.selectedDay] || (state.workouts[state.selectedDay] = []);
      if (id) {
        const idx = list.findIndex(x => x.id === id);
        if (idx > -1) list[idx] = { ...list[idx], ...payload };
      } else {
        list.push({ id: `w-${Date.now()}`, ...payload, done: false });
      }
      saveState();
      closeExerciseModal();
      renderWorkouts();
    }

    function confirmDeleteExercise(id) {
      const ex = (state.workouts[state.selectedDay] || []).find(x => x.id === id);
      if (!ex) return;
      openConfirmModal('Delete exercise?', `Delete "${ex.name}" from Day ${state.selectedDay}?`, 'Delete', () => {
        state.workouts[state.selectedDay] = state.workouts[state.selectedDay].filter(x => x.id !== id);
        saveState();
        renderWorkouts();
      });
    }

    function confirmStartNewWeek() {
      openConfirmModal('Start new week?', 'Clear all workout checkmarks across Days 1–7 to begin a fresh week?', 'Clear checkmarks', () => {
        for (let d = 1; d <= 7; d++) {
          (state.workouts[d] || []).forEach(ex => ex.done = false);
        }
        saveState();
        renderWorkouts();
      });
    }

    /* ==================== RENDER: MEALS ==================== */
    function renderMeals() {
      renderDayPills('meal-day-pills', 'meals');
      const d = state.selectedDay;
      document.getElementById('meal-day-title').textContent = `Day ${d} Meal Plan`;

      const meals = state.meals[d] || [];
      const eaten = meals.filter(m => m.checked);
      const sum = (arr, key) => arr.reduce((s, m) => s + Number(m[key] || 0), 0);

      const calE = sum(eaten, 'cal'), calP = sum(meals, 'cal');
      const proE = sum(eaten, 'pro'), proP = sum(meals, 'pro');
      const carbE = sum(eaten, 'carb'), carbP = sum(meals, 'carb');
      const fatE = sum(eaten, 'fat'), fatP = sum(meals, 'fat');

      document.getElementById('tot-cal-eaten').textContent = calE;
      document.getElementById('tot-cal-plan').textContent = calP;
      document.getElementById('bar-cal').style.width = `${calP ? Math.min(100, Math.round(calE / calP * 100)) : 0}%`;

      document.getElementById('tot-pro-eaten').textContent = proE;
      document.getElementById('tot-pro-plan').textContent = proP;
      document.getElementById('bar-pro').style.width = `${proP ? Math.min(100, Math.round(proE / proP * 100)) : 0}%`;

      document.getElementById('tot-carb-eaten').textContent = carbE;
      document.getElementById('tot-carb-plan').textContent = carbP;
      document.getElementById('bar-carb').style.width = `${carbP ? Math.min(100, Math.round(carbE / carbP * 100)) : 0}%`;

      document.getElementById('tot-fat-eaten').textContent = fatE;
      document.getElementById('tot-fat-plan').textContent = fatP;
      document.getElementById('bar-fat').style.width = `${fatP ? Math.min(100, Math.round(fatE / fatP * 100)) : 0}%`;

      document.getElementById('tot-water').textContent = Number(state.water[d] || 0).toFixed(2);

      const grid = document.getElementById('meal-cards-grid');
      grid.innerHTML = '';

      if (meals.length === 0) {
        grid.innerHTML = `<div class="col-span-full bg-surface border border-dashed border-border rounded-2xl p-10 text-center text-muted text-sm">No meals added for Day ${d} yet. Click <strong>+ Add recipe</strong> to begin.</div>`;
        return;
      }

      meals.forEach(m => {
        const card = document.createElement('div');
        card.className = `overflow-hidden rounded-2xl border transition-all flex flex-col ${m.checked ? 'bg-bg/60 border-border opacity-75' : 'bg-surface border-border hover:border-accent/50'}`;
        card.innerHTML = `
          <div class="relative h-40 bg-surface2 overflow-hidden">
            <img src="${m.photo || MEAL_PHOTOS.chicken}" alt="${m.name}" class="w-full h-full object-cover" onerror="this.src='https://placehold.co/600x360/27292E/FF7A1A?text=Meal'" />
            <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-transparent to-black/30"></div>
            <span class="absolute top-3 left-3 px-2.5 py-1 rounded-full bg-bg/85 border border-border text-[11px] font-bold text-accent">${m.slot}</span>
            <div class="absolute top-3 right-3">
              <input type="checkbox" class="ab-checkbox" ${m.checked ? 'checked' : ''} onchange="toggleMealCheck('${m.id}', 'meals')" aria-label="Mark ${m.name} eaten" />
            </div>
          </div>
          <div class="p-4 flex-1 flex flex-col">
            <h3 class="font-bold text-base text-text leading-snug mb-2 ${m.checked ? 'line-through text-muted' : ''}">${m.name}</h3>
            <div class="flex flex-wrap gap-2 mb-4">
              <span class="px-2.5 py-1 rounded-lg bg-bg border border-border text-xs font-semibold text-text">${m.cal} kcal</span>
              <span class="px-2.5 py-1 rounded-lg bg-teal/15 border border-teal/30 text-xs font-semibold text-teal">${m.pro}g protein</span>
            </div>
            <div class="mt-auto flex items-center justify-between gap-2 pt-3 border-t border-border">
              <button onclick="openViewRecipeModal('${m.id}')" class="px-3.5 py-1.5 rounded-full bg-accent/15 hover:bg-accent text-accent hover:text-[#1C1E21] text-xs font-bold transition-colors">
                View recipe
              </button>
              <div class="flex items-center gap-1">
                <button onclick="openRecipeModal('${m.id}')" title="Edit recipe" class="p-1.5 rounded-lg text-muted hover:text-text hover:bg-surface2 transition-colors">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z"/></svg>
                </button>
                <button onclick="confirmDeleteRecipe('${m.id}')" title="Delete recipe" class="p-1.5 rounded-lg text-muted hover:text-danger hover:bg-danger/10 transition-colors">
                  <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16"/></svg>
                </button>
              </div>
            </div>
          </div>
        `;
        grid.appendChild(card);
      });
    }

    function toggleMealCheck(id, fromPage) {
      const m = (state.meals[state.selectedDay] || []).find(x => x.id === id);
      if (m) {
        m.checked = !m.checked;
        saveState();
        if (fromPage === 'home') renderHome();
        else renderMeals();
      }
    }

    function adjustWater(delta) {
      const d = state.selectedDay;
      state.water[d] = Math.max(0, Math.round(((state.water[d] || 0) + delta) * 100) / 100);
      saveState();
      renderMeals();
    }

    function openViewRecipeModal(id) {
      const m = (state.meals[state.selectedDay] || []).find(x => x.id === id);
      if (!m) return;
      document.getElementById('vr-photo').src = m.photo || MEAL_PHOTOS.chicken;
      document.getElementById('vr-slot').textContent = m.slot;
      document.getElementById('vr-prep').textContent = `⏱ ${m.prep || '15 min'}`;
      document.getElementById('vr-name').textContent = m.name;
      document.getElementById('vr-cal').textContent = m.cal;
      document.getElementById('vr-pro').textContent = `${m.pro}g`;
      document.getElementById('vr-carb').textContent = `${m.carb}g`;
      document.getElementById('vr-fat').textContent = `${m.fat}g`;

      const ingUl = document.getElementById('vr-ingredients');
      ingUl.innerHTML = '';
      m.ingChecked = m.ingChecked || {};
      (m.ingredients || []).forEach((ing, idx) => {
        const checked = !!m.ingChecked[idx];
        const li = document.createElement('li');
        li.className = 'flex items-center gap-3 p-2.5 rounded-xl bg-bg border border-border';
        li.innerHTML = `
          <input type="checkbox" class="ab-checkbox" ${checked ? 'checked' : ''} onchange="toggleIngredient('${m.id}', ${idx})" />
          <span class="text-sm ${checked ? 'line-through text-muted' : 'text-text'}">${ing}</span>
        `;
        ingUl.appendChild(li);
      });

      const stepsOl = document.getElementById('vr-steps');
      stepsOl.innerHTML = '';
      (m.steps || []).forEach(st => {
        const li = document.createElement('li');
        li.textContent = st;
        stepsOl.appendChild(li);
      });

      const modal = document.getElementById('view-recipe-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function toggleIngredient(mealId, idx) {
      const m = (state.meals[state.selectedDay] || []).find(x => x.id === mealId);
      if (!m) return;
      m.ingChecked = m.ingChecked || {};
      m.ingChecked[idx] = !m.ingChecked[idx];
      saveState();
      openViewRecipeModal(mealId);
    }

    function closeViewRecipeModal() {
      const modal = document.getElementById('view-recipe-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openRecipeModal(id = null) {
      const modal = document.getElementById('recipe-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.getElementById('recipe-form').reset();
      document.getElementById('rec-id').value = id || '';
      if (id) {
        const m = (state.meals[state.selectedDay] || []).find(x => x.id === id);
        if (m) {
          document.getElementById('recipe-modal-title').textContent = 'Edit Recipe';
          document.getElementById('rec-name').value = m.name;
          document.getElementById('rec-slot').value = m.slot;
          document.getElementById('rec-cal').value = m.cal;
          document.getElementById('rec-pro').value = m.pro;
          document.getElementById('rec-carb').value = m.carb;
          document.getElementById('rec-fat').value = m.fat;
          document.getElementById('rec-prep').value = m.prep || '15 min';
          document.getElementById('rec-photo').value = m.photo || '';
          document.getElementById('rec-ingredients').value = (m.ingredients || []).join('\n');
          document.getElementById('rec-steps').value = (m.steps || []).join('\n');
        }
      } else {
        document.getElementById('recipe-modal-title').textContent = 'Add Recipe';
      }
    }

    function closeRecipeModal() {
      const modal = document.getElementById('recipe-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function saveRecipe(e) {
      e.preventDefault();
      const id = document.getElementById('rec-id').value;
      const payload = {
        name: document.getElementById('rec-name').value.trim(),
        slot: document.getElementById('rec-slot').value,
        cal: Number(document.getElementById('rec-cal').value) || 0,
        pro: Number(document.getElementById('rec-pro').value) || 0,
        carb: Number(document.getElementById('rec-carb').value) || 0,
        fat: Number(document.getElementById('rec-fat').value) || 0,
        prep: document.getElementById('rec-prep').value.trim(),
        photo: document.getElementById('rec-photo').value.trim() || MEAL_PHOTOS.chicken,
        ingredients: document.getElementById('rec-ingredients').value.split('\n').map(s => s.trim()).filter(Boolean),
        steps: document.getElementById('rec-steps').value.split('\n').map(s => s.trim()).filter(Boolean)
      };
      const list = state.meals[state.selectedDay] || (state.meals[state.selectedDay] = []);
      if (id) {
        const idx = list.findIndex(x => x.id === id);
        if (idx > -1) list[idx] = { ...list[idx], ...payload };
      } else {
        list.push({ id: `m-${Date.now()}`, ...payload, checked: false, ingChecked: {} });
      }
      saveState();
      closeRecipeModal();
      renderMeals();
    }

    function confirmDeleteRecipe(id) {
      const m = (state.meals[state.selectedDay] || []).find(x => x.id === id);
      if (!m) return;
      openConfirmModal('Delete recipe?', `Delete "${m.name}" from Day ${state.selectedDay}?`, 'Delete', () => {
        state.meals[state.selectedDay] = state.meals[state.selectedDay].filter(x => x.id !== id);
        saveState();
        renderMeals();
      });
    }

    /* ==================== RENDER: CALENDAR ==================== */
    function changeCalendarMonth(delta) {
      state.calMonth += delta;
      if (state.calMonth < 0) { state.calMonth = 11; state.calYear--; }
      if (state.calMonth > 11) { state.calMonth = 0; state.calYear++; }
      saveState();
      renderCalendar();
    }

    function selectCalendarDate(key) {
      state.selectedDateKey = key;
      saveState();
      renderCalendar();
    }

    function flashDrawerSaved() {
      const toast = document.getElementById('drawer-saved-toast');
      if (!toast) return;
      toast.classList.remove('hidden');
      clearTimeout(flashDrawerSaved._t);
      flashDrawerSaved._t = setTimeout(() => toast.classList.add('hidden'), 1400);
    }

    function toggleDrawerFlag(field) {
      const key = state.selectedDateKey || TODAY_KEY;
      const cur = state.calendarLogs[key] || { workoutDone: false, mealDone: false, weight: '' };
      cur[field] = !cur[field];
      if (!cur.workoutDone && !cur.mealDone && !cur.weight) {
        delete state.calendarLogs[key];
      } else {
        state.calendarLogs[key] = cur;
      }
      saveState();
      renderCalendar();
      flashDrawerSaved();
    }

    function saveDrawerWeight() {
      const key = state.selectedDateKey || TODAY_KEY;
      const weightVal = document.getElementById('drawer-weight').value.trim();
      const cur = state.calendarLogs[key] || { workoutDone: false, mealDone: false, weight: '' };
      cur.weight = weightVal;
      if (!cur.workoutDone && !cur.mealDone && !cur.weight) {
        delete state.calendarLogs[key];
      } else {
        state.calendarLogs[key] = cur;
      }
      saveState();
      renderCalendar();
      flashDrawerSaved();
    }

    function renderCalendar() {
      const y = state.calYear;
      const m = state.calMonth;
      const ymPrefix = `${y}-${String(m + 1).padStart(2, '0')}-`;

      document.getElementById('cal-month-heading').textContent = `${SHORT_MONTHS[m].toUpperCase()} ${y}`;

      let wCount = 0, mCount = 0, weightSum = 0, weightEntries = 0;
      Object.entries(state.calendarLogs).forEach(([k, v]) => {
        if (k.startsWith(ymPrefix)) {
          if (v.workoutDone) wCount++;
          if (v.mealDone) mCount++;
          const numW = parseFloat(v.weight);
          if (!Number.isNaN(numW) && numW > 0) {
            weightSum += numW;
            weightEntries++;
          }
        }
      });
      document.getElementById('cal-stat-streak').textContent = `${calculateStreak()}d`;
      document.getElementById('cal-stat-workouts').textContent = wCount;
      document.getElementById('cal-stat-meals').textContent = mCount;
      document.getElementById('cal-stat-avg-weight').textContent = weightEntries > 0 ? `${(weightSum / weightEntries).toFixed(1)}` : '--';

      const firstWeekday = new Date(y, m, 1).getDay();
      const daysInMonth = new Date(y, m + 1, 0).getDate();
      const grid = document.getElementById('calendar-days-grid');
      grid.innerHTML = '';

      for (let i = 0; i < firstWeekday; i++) {
        const empty = document.createElement('div');
        empty.className = 'h-[68px] sm:h-[82px] rounded-xl';
        grid.appendChild(empty);
      }

      for (let d = 1; d <= daysInMonth; d++) {
        const key = formatDateKey(y, m, d);
        const log = state.calendarLogs[key] || {};
        const splitDay = getSplitDayForDateKey(key);
        const isSelected = key === state.selectedDateKey;
        const isToday = key === TODAY_KEY;

        const cell = document.createElement('button');
        cell.onclick = () => selectCalendarDate(key);
        cell.className = `h-[68px] sm:h-[82px] p-1.5 sm:p-2.5 rounded-xl border text-center flex flex-col items-center justify-between transition-all active:scale-[0.97] ${
          isSelected
            ? 'bg-surface2 border-accent orange-glow-sm'
            : isToday
              ? 'bg-bg border-accent/60 hover:border-accent'
              : 'bg-bg border-border hover:border-muted/60'
        }`;
        cell.innerHTML = `
          <span class="text-xs sm:text-sm font-bold leading-none ${isSelected || isToday ? 'text-accent' : 'text-text'}">${d}</span>
          <span class="text-[9px] sm:text-[11px] font-medium text-muted truncate w-full">${SHORT_SPLIT_LABELS[splitDay]}</span>
          <span class="flex items-center justify-center gap-1.5">
            <span class="w-2 h-2 rounded-full ${log.workoutDone ? 'bg-accent' : 'bg-border/70'}"></span>
            <span class="w-2 h-2 rounded-full ${log.mealDone ? 'bg-teal' : 'bg-border/70'}"></span>
          </span>
        `;
        grid.appendChild(cell);
      }

      // Render Compact Drawer
      const selKey = state.selectedDateKey || TODAY_KEY;
      const selDt = parseDateKey(selKey);
      const selSplitDay = getSplitDayForDateKey(selKey);
      const selLog = state.calendarLogs[selKey] || {};

      const heading = `${SHORT_DAYS[selDt.getDay()]}, ${SHORT_MONTHS[selDt.getMonth()].toUpperCase()} ${selDt.getDate()} — DAY ${selSplitDay} (${DAY_LABELS[selSplitDay].toUpperCase()})`;
      document.getElementById('drawer-title').textContent = heading;

      const wBtn = document.getElementById('drawer-btn-workout');
      const wDot = document.getElementById('drawer-workout-dot');
      const wState = document.getElementById('drawer-workout-state');
      if (selLog.workoutDone) {
        wBtn.className = 'flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border border-accent bg-accent/15 text-accent font-bold text-sm transition-all active:scale-[0.98]';
        wDot.className = 'w-2.5 h-2.5 rounded-full bg-accent';
        wState.textContent = 'Done';
      } else {
        wBtn.className = 'flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border border-border bg-bg text-text hover:border-accent/60 font-bold text-sm transition-all active:scale-[0.98]';
        wDot.className = 'w-2.5 h-2.5 rounded-full bg-border';
        wState.textContent = 'Mark';
      }

      const mBtn = document.getElementById('drawer-btn-meal');
      const mDot = document.getElementById('drawer-meal-dot');
      const mState = document.getElementById('drawer-meal-state');
      if (selLog.mealDone) {
        mBtn.className = 'flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border border-teal bg-teal/15 text-teal font-bold text-sm transition-all active:scale-[0.98]';
        mDot.className = 'w-2.5 h-2.5 rounded-full bg-teal';
        mState.textContent = 'Hit';
      } else {
        mBtn.className = 'flex items-center justify-between gap-3 px-4 py-3.5 rounded-xl border border-border bg-bg text-text hover:border-teal/60 font-bold text-sm transition-all active:scale-[0.98]';
        mDot.className = 'w-2.5 h-2.5 rounded-full bg-border';
        mState.textContent = 'Mark';
      }

      document.getElementById('drawer-weight').value = selLog.weight || '';
      document.getElementById('drawer-jump-workout').onclick = () => navigate('workouts', selSplitDay);
      document.getElementById('drawer-jump-meal').onclick = () => navigate('meals', selSplitDay);
    }

    /* ==================== CONFIRMATION MODAL ==================== */
    let confirmCallback = null;
    function openConfirmModal(title, message, btnText, onConfirm) {
      document.getElementById('confirm-title').textContent = title;
      document.getElementById('confirm-message').textContent = message;
      document.getElementById('confirm-ok-btn').textContent = btnText;
      confirmCallback = onConfirm;
      const modal = document.getElementById('confirm-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }
    function closeConfirmModal() {
      const modal = document.getElementById('confirm-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      confirmCallback = null;
    }
    document.getElementById('confirm-ok-btn').addEventListener('click', () => {
      if (confirmCallback) confirmCallback();
      closeConfirmModal();
    });

    /* Boot */
    navigate(state.currentPage || 'home');
  </script>
</body>
</html>
