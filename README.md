<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Golden Tech IT — Weekly Sales Target & Bonus Tracker</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            gold: {
              50: '#fffbeb',
              100: '#fef3c7',
              200: '#fde68a',
              300: '#fcd34d',
              400: '#fbbf24',
              500: '#f59e0b',
              600: '#d97706',
              700: '#b45309',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Custom subtle scrollbars and number input clean-up */
    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      opacity: 1;
    }
    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- Toast Notification Container -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

  <!-- Top Navigation Header -->
  <header class="bg-slate-900 text-white border-b border-slate-800 sticky top-0 z-30 shadow-md">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-4">
      <!-- Brand Identity -->
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-amber-400 to-amber-600 flex items-center justify-center text-slate-950 font-extrabold text-lg shadow-inner">
          GT
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg font-bold tracking-tight text-white">Golden Tech IT</h1>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-medium bg-amber-500/20 text-amber-300 border border-amber-500/30">
              Sales & Bonus Portal
            </span>
          </div>
          <p class="text-xs text-slate-400">Weekly Target Calculation & Incentive Management</p>
        </div>
      </div>

      <!-- Global Action Buttons -->
      <div class="flex flex-wrap items-center gap-2">
        <!-- Language Toggle (Bangla / English) -->
        <button id="lang-toggle-btn" onclick="toggleLanguage()" title="Switch between Bangla and English" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-amber-300 border border-slate-700 transition cursor-pointer">
          <i class="fa-solid fa-language"></i>
          <span id="lang-label">বাংলা</span>
        </button>

        <!-- Role Mode Badge & Quick Switcher -->
        <button id="role-toggle-btn" onclick="toggleRoleMode()" title="Switch between Admin and View Only mode" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold border transition cursor-pointer">
          <i id="role-icon" class="fa-solid fa-shield-halved"></i>
          <span id="role-label">Admin Mode</span>
        </button>

        <button onclick="openShareModal()" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 text-xs sm:text-sm font-medium border border-amber-500/30 transition cursor-pointer">
          <i class="fa-solid fa-link"></i>
          <span>Access Links</span>
        </button>

        <button id="btn-rules" onclick="openRulesModal()" class="admin-only inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-medium border border-slate-700 transition cursor-pointer">
          <i class="fa-solid fa-sliders text-amber-400"></i>
          <span>Rules & Bonus</span>
        </button>

        <button id="btn-employees" onclick="openAgentsModal()" class="admin-only inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-medium border border-slate-700 transition cursor-pointer">
          <i class="fa-solid fa-users-gear text-sky-400"></i>
          <span>Employees</span>
        </button>

        <button onclick="exportCurrentCSV()" class="inline-flex items-center gap-1.5 px-3 py-2 rounded-lg bg-emerald-600 hover:bg-emerald-500 text-white text-xs sm:text-sm font-medium shadow-sm transition cursor-pointer">
          <i class="fa-solid fa-file-csv"></i>
          <span class="hidden sm:inline">Export CSV</span>
        </button>

        <button id="btn-reset" onclick="openResetModal()" title="Reset to Google Sheet Defaults" class="admin-only inline-flex items-center gap-1.5 px-2.5 py-2 rounded-lg bg-slate-800 hover:bg-rose-950/70 text-slate-400 hover:text-rose-300 text-xs sm:text-sm font-medium border border-slate-700 hover:border-rose-800 transition cursor-pointer">
          <i class="fa-solid fa-rotate-left"></i>
        </button>
      </div>
    </div>

    <!-- Week & Summary Switcher Bar -->
    <div class="bg-slate-950/60 border-t border-slate-800/80">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between gap-2 overflow-x-auto py-2">
        <div id="week-tabs" class="flex items-center gap-1.5 min-w-max">
          <!-- Rendered dynamically by JS -->
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button onclick="toggleCalendarPanel()" class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-sky-300 border border-slate-700 transition cursor-pointer">
            <i class="fa-solid fa-calendar-days"></i>
            <span>Calendar Selector</span>
            <i id="calendar-chevron" class="fa-solid fa-chevron-down text-[10px]"></i>
          </button>
          <button onclick="addNewWeekCycle()" class="admin-only inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-medium text-amber-400 hover:bg-slate-800 transition shrink-0 cursor-pointer">
            <i class="fa-solid fa-plus"></i>
            <span>New Week</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

    <!-- View-Only Mode Banner (Shown automatically when role === 'view') -->
    <div id="view-only-banner" class="hidden rounded-2xl bg-amber-50 border border-amber-200 px-4 py-3 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 text-xs sm:text-sm text-amber-900 shadow-xs">
      <div class="flex items-center gap-2.5">
        <span class="w-7 h-7 rounded-lg bg-amber-200/80 text-amber-900 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-eye"></i>
        </span>
        <div>
          <strong class="font-bold">View Only Mode Active:</strong> Data editing, rule updates, employee changes, and period resets are locked. You can browse calendars, inspect targets/bonuses, and export CSVs.
        </div>
      </div>
      <button onclick="openShareModal()" class="self-start sm:self-center inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-amber-900 text-white text-xs font-semibold hover:bg-amber-800 transition cursor-pointer shrink-0">
        <i class="fa-solid fa-key"></i> Admin Access / Links
      </button>
    </div>

    <!-- Interactive Calendar & Period Selector Panel -->
    <section id="calendar-panel" class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
      <div class="px-5 py-3.5 bg-slate-50/80 border-b border-slate-200 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-2.5">
          <div class="w-8 h-8 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center">
            <i class="fa-solid fa-calendar-week"></i>
          </div>
          <div>
            <h2 class="text-sm sm:text-base font-bold text-slate-900">Year, Month & Week Calendar Navigator</h2>
            <p class="text-[11px] sm:text-xs text-slate-500">Select any Year, Month, and Week to jump between periods or initialize new reporting weeks without losing history.</p>
          </div>
        </div>
        <button onclick="jumpToCurrentDatePeriod()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-white hover:bg-slate-100 text-slate-700 border border-slate-300 text-xs font-semibold transition cursor-pointer">
          <i class="fa-solid fa-crosshairs text-sky-600"></i> Jump to Today (Dec 2026)
        </button>
      </div>

      <div id="calendar-panel-body" class="p-5 grid grid-cols-1 lg:grid-cols-12 gap-6">
        <!-- Left 5 Cols: Year, Month & Week Selector Controls -->
        <div class="lg:col-span-5 space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label for="cal-year-select" class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Year</label>
              <select id="cal-year-select" onchange="onCalendarFilterChange()" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500">
                <option value="2025">2025</option>
                <option value="2026" selected>2026</option>
                <option value="2027">2027</option>
              </select>
            </div>

            <div>
              <label for="cal-month-select" class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Month</label>
              <select id="cal-month-select" onchange="onCalendarFilterChange()" class="w-full rounded-xl border border-slate-300 bg-white px-3 py-2 text-sm font-semibold text-slate-800 focus:outline-none focus:ring-2 focus:ring-sky-500">
                <option value="0">January</option>
                <option value="1">February</option>
                <option value="2">March</option>
                <option value="3">April</option>
                <option value="4">May</option>
                <option value="5">June</option>
                <option value="6">July</option>
                <option value="7">August</option>
                <option value="8">September</option>
                <option value="9">October</option>
                <option value="10">November</option>
                <option value="11" selected>December</option>
              </select>
            </div>
          </div>

          <!-- Week Pills (Week 1 - Week 4 + Monthly Summary) -->
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Week / View in Selected Month</label>
            <div id="cal-week-pills" class="grid grid-cols-2 sm:grid-cols-3 gap-2">
              <!-- Populated dynamically by JS -->
            </div>
          </div>

          <!-- Selected Period Status & Action -->
          <div id="cal-selected-status-box" class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/90 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
            <!-- Populated dynamically by JS -->
          </div>
        </div>

        <!-- Right 7 Cols: Interactive Mini Month Calendar Grid -->
        <div class="lg:col-span-7 bg-slate-50/70 rounded-2xl border border-slate-200/80 p-4 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2">
                <button onclick="stepCalendarMonth(-1)" title="Previous Month" class="w-8 h-8 rounded-lg bg-white hover:bg-slate-100 border border-slate-200 flex items-center justify-center text-slate-600 cursor-pointer">
                  <i class="fa-solid fa-chevron-left text-xs"></i>
                </button>
                <h3 id="mini-cal-heading" class="text-sm sm:text-base font-bold text-slate-900 px-1">December 2026</h3>
                <button onclick="stepCalendarMonth(1)" title="Next Month" class="w-8 h-8 rounded-lg bg-white hover:bg-slate-100 border border-slate-200 flex items-center justify-center text-slate-600 cursor-pointer">
                  <i class="fa-solid fa-chevron-right text-xs"></i>
                </button>
              </div>
              <div class="flex items-center gap-3 text-[11px] text-slate-500">
                <span class="inline-flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-xs bg-amber-400 inline-block"></span> Active Week</span>
                <span class="inline-flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-xs bg-emerald-100 border border-emerald-400 inline-block"></span> Saved Data</span>
              </div>
            </div>

            <!-- Weekday Headers -->
            <div class="grid grid-cols-7 gap-1 text-center text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-1.5">
              <div>Sun</div><div>Mon</div><div>Tue</div><div>Wed</div><div>Thu</div><div>Fri</div><div>Sat</div>
            </div>

            <!-- Calendar Day Cells -->
            <div id="mini-cal-grid" class="grid grid-cols-7 gap-1 text-xs tabular-nums">
              <!-- Populated dynamically by JS -->
            </div>
          </div>

          <div class="mt-3 pt-2.5 border-t border-slate-200/80 flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-500">
            <span>Click any day or week row to select and load that week's sheet.</span>
            <span id="mini-cal-week-summary" class="font-semibold text-slate-700"></span>
          </div>
        </div>
      </div>
    </section>

    <!-- Active Period Header Banner & Active Rule Summary -->
    <div class="bg-white rounded-2xl border border-slate-200/90 p-4 sm:p-5 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
      <div>
        <div class="flex flex-wrap items-center gap-2.5">
          <h2 id="active-period-title" class="text-lg sm:text-xl font-bold text-slate-900">Dec Week 1</h2>
          <span id="active-period-dates" class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-slate-100 text-slate-600 text-xs font-medium">
            <i class="fa-regular fa-calendar text-slate-400"></i>
            <span>06 Dec 2026 - 12 Dec 2026</span>
          </span>
          <span id="autosave-badge" class="inline-flex items-center gap-1 text-[11px] font-medium text-emerald-600 bg-emerald-50 px-2 py-0.5 rounded-full">
            <i class="fa-solid fa-cloud-check"></i> Saved locally
          </span>
        </div>
        <p id="active-rule-caption" class="text-xs sm:text-sm text-slate-500 mt-1">
          Target: <strong class="text-slate-700">4% TU</strong> + <strong class="text-slate-700">6% Others</strong> (10% Total) • TU Deficit covered at <strong class="text-slate-700">1.5x</strong> excess Others • Base Bonus: <strong class="text-slate-700">500 BDT</strong> (+30/TU, +20/Others)
        </p>
      </div>

      <!-- Quick Date Edit or Quick Fill Controls (Visible on Week Tabs) -->
      <div id="week-toolbar" class="admin-only flex flex-wrap items-center gap-2">
        <button onclick="openEditWeekModal()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-100 hover:bg-slate-200/80 text-slate-700 text-xs font-semibold transition cursor-pointer">
          <i class="fa-regular fa-pen-to-square"></i> Edit Week Dates
        </button>
        <button onclick="clearCurrentWeekData()" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold transition cursor-pointer">
          <i class="fa-solid fa-eraser"></i> Zero Out Week
        </button>
      </div>
    </div>

    <!-- KPI Summary Cards -->
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
      <!-- KPI 1: Total Leads Assigned -->
      <div class="bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Leads Assigned</span>
          <div class="w-9 h-9 rounded-xl bg-indigo-50 text-indigo-600 flex items-center justify-center">
            <i class="fa-solid fa-user-plus"></i>
          </div>
        </div>
        <div class="mt-3 flex items-baseline gap-2">
          <span id="kpi-leads" class="text-2xl sm:text-3xl font-extrabold text-slate-900 tabular-nums">0</span>
          <span class="text-xs text-slate-400">total leads</span>
        </div>
        <div class="mt-2 text-xs text-slate-500 flex items-center justify-between">
          <span>Avg per employee:</span>
          <span id="kpi-avg-leads" class="font-semibold text-slate-700 tabular-nums">0</span>
        </div>
      </div>

      <!-- KPI 2: Actual vs Target Sales -->
      <div class="bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Actual vs Target Sales</span>
          <div class="w-9 h-9 rounded-xl bg-sky-50 text-sky-600 flex items-center justify-center">
            <i class="fa-solid fa-chart-line"></i>
          </div>
        </div>
        <div class="mt-3 flex items-baseline gap-2">
          <span id="kpi-actual-sales" class="text-2xl sm:text-3xl font-extrabold text-slate-900 tabular-nums">0</span>
          <span class="text-xs text-slate-400 tabular-nums">/ <span id="kpi-target-sales">0.0</span> target</span>
        </div>
        <div class="mt-2.5">
          <div class="w-full bg-slate-100 rounded-full h-2 overflow-hidden">
            <div id="kpi-sales-bar" class="bg-sky-500 h-2 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
          <div class="mt-1 flex justify-between text-[11px] text-slate-500 tabular-nums">
            <span id="kpi-tu-breakdown">TU: 0 / 0</span>
            <span id="kpi-others-breakdown">Others: 0 / 0</span>
          </div>
        </div>
      </div>

      <!-- KPI 3: Targets Achieved -->
      <div class="bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold uppercase tracking-wider text-slate-500">Targets Achieved</span>
          <div class="w-9 h-9 rounded-xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
            <i class="fa-solid fa-trophy"></i>
          </div>
        </div>
        <div class="mt-3 flex items-baseline gap-2">
          <span id="kpi-achieved-count" class="text-2xl sm:text-3xl font-extrabold text-emerald-600 tabular-nums">0</span>
          <span id="kpi-achieved-total" class="text-xs text-slate-400 tabular-nums">/ 6 employees</span>
        </div>
        <div class="mt-2 text-xs text-slate-500 flex items-center justify-between">
          <span>Qualification rate:</span>
          <span id="kpi-achieved-rate" class="font-semibold text-emerald-700 tabular-nums">0%</span>
        </div>
      </div>

      <!-- KPI 4: Total Bonus Payout -->
      <div class="bg-gradient-to-br from-slate-900 to-slate-800 text-white rounded-2xl border border-slate-800 p-5 shadow-sm">
        <div class="flex items-center justify-between">
          <span class="text-xs font-semibold uppercase tracking-wider text-amber-300">Total Bonus Payout</span>
          <div class="w-9 h-9 rounded-xl bg-amber-500/20 text-amber-400 flex items-center justify-center border border-amber-500/30">
            <i class="fa-solid fa-bangladeshi-taka-sign"></i>
          </div>
        </div>
        <div class="mt-3 flex items-baseline gap-1.5">
          <span id="kpi-total-bonus" class="text-2xl sm:text-3xl font-extrabold text-white tabular-nums">0</span>
          <span class="text-xs font-semibold text-amber-400">BDT</span>
        </div>
        <div class="mt-2 text-xs text-slate-300 flex items-center justify-between tabular-nums">
          <span id="kpi-base-bonus-split">Base: 0 BDT</span>
          <span id="kpi-extra-bonus-split" class="text-amber-300 font-medium">Extra: 0 BDT</span>
        </div>
      </div>
    </div>

    <!-- WEEKLY VIEW CONTAINER -->
    <div id="weekly-view" class="space-y-6">
      <!-- Interactive Sales & Bonus Table Card -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
        <div class="px-5 py-4 border-b border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 bg-slate-50/70">
          <div>
            <h3 class="text-base font-bold text-slate-900">Employee Performance & Bonus Sheet</h3>
            <p class="text-xs text-slate-500">Edit <strong>Leads</strong>, <strong>Actual TU</strong>, or <strong>Actual Others</strong> directly below — targets & bonuses update automatically.</p>
          </div>
          <div class="flex items-center gap-3 text-xs text-slate-500">
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-500"></span> Achieved</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-rose-400"></span> Not Achieved</span>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/80 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-600">
                <th class="py-3 px-4 sticky left-0 bg-slate-100 z-10 min-w-[190px]">Employee Name (ID)</th>
                <th class="py-3 px-3 text-center min-w-[105px] bg-indigo-50/60 text-indigo-900">Leads Assigned</th>
                <th class="py-3 px-3 text-right min-w-[85px]">Target TU<br><span class="text-[10px] font-normal text-slate-400" id="th-tu-pct">(4%)</span></th>
                <th class="py-3 px-3 text-right min-w-[95px]">Target Others<br><span class="text-[10px] font-normal text-slate-400" id="th-others-pct">(6%)</span></th>
                <th class="py-3 px-3 text-right min-w-[90px]">Total Target<br><span class="text-[10px] font-normal text-slate-400" id="th-total-pct">(10%)</span></th>
                <th class="py-3 px-3 text-center min-w-[105px] bg-sky-50/70 text-sky-900">Actual TU</th>
                <th class="py-3 px-3 text-center min-w-[115px] bg-sky-50/70 text-sky-900">Actual Others</th>
                <th class="py-3 px-3 text-right min-w-[85px]">Total Actual</th>
                <th class="py-3 px-3 text-center min-w-[155px]">Target Status & Insight</th>
                <th class="py-3 px-3 text-right min-w-[85px]">Extra TU<br><span class="text-[10px] font-normal text-slate-400">Sales</span></th>
                <th class="py-3 px-3 text-right min-w-[95px]">Extra Others<br><span class="text-[10px] font-normal text-slate-400">Net Sales</span></th>
                <th class="py-3 px-3 text-right min-w-[95px]">Base Bonus<br><span class="text-[10px] font-normal text-slate-400">(BDT)</span></th>
                <th class="py-3 px-3 text-right min-w-[105px]">Extra Bonus<br><span class="text-[10px] font-normal text-slate-400">(BDT)</span></th>
                <th class="py-3 px-4 text-right min-w-[115px] bg-amber-50/70 text-amber-950">Total Bonus<br><span class="text-[10px] font-normal text-amber-700">(BDT)</span></th>
              </tr>
            </thead>
            <tbody id="sales-table-body" class="divide-y divide-slate-200/80 text-sm tabular-nums">
              <!-- Populated dynamically via JS -->
            </tbody>
            <tfoot id="sales-table-foot" class="bg-slate-900 text-white font-semibold text-xs sm:text-sm tabular-nums">
              <!-- Totals row populated dynamically via JS -->
            </tfoot>
          </table>
        </div>
      </div>

      <!-- Visual Analytics & Rule Formula Guide -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <!-- Chart 1: Target vs Actual Sales -->
        <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm flex flex-col">
          <div class="flex items-center justify-between mb-4">
            <div>
              <h3 class="text-base font-bold text-slate-900">Target vs. Actual Sales by Employee</h3>
              <p class="text-xs text-slate-500">Comparison of required total target against actual TU & Others sales</p>
            </div>
          </div>
          <div class="relative flex-1 min-h-[270px]">
            <canvas id="salesChart"></canvas>
          </div>
        </div>

        <!-- Rule & Substitution Logic Explainer Card -->
        <div class="bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm flex flex-col justify-between space-y-4">
          <div>
            <div class="flex items-center gap-2 text-slate-900 font-bold text-base mb-2">
              <div class="w-8 h-8 rounded-lg bg-amber-100 text-amber-700 flex items-center justify-center">
                <i class="fa-solid fa-scale-balanced"></i>
              </div>
              <h3>Bonus & Substitution Rules</h3>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed mb-3">
              Every employee must achieve both category targets to unlock bonuses. If TransUnion (TU) falls short, surplus Others sales can cover the gap:
            </p>

            <ul id="rules-summary-list" class="space-y-2.5 text-xs text-slate-700">
              <!-- Dynamically rendered from current rules -->
            </ul>
          </div>

          <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200/80 text-xs text-slate-600">
            <div class="font-semibold text-slate-800 mb-1 flex items-center gap-1.5">
              <i class="fa-solid fa-lightbulb text-amber-500"></i> Example (Substitution)
            </div>
            <p class="leading-relaxed">
              If Target TU is <strong>6.0</strong> (Actual <strong>5.0</strong> &rarr; deficit 1.0) and Target Others is <strong>9.0</strong>, the employee needs <strong>1.5</strong> extra Others (10.5 total) to cover the 1.0 TU deficit and still earn the <strong>500 BDT</strong> base bonus.
            </p>
          </div>
        </div>
      </div>
    </div>

    <!-- MONTHLY SUMMARY VIEW CONTAINER (Hidden when viewing an individual week) -->
    <div id="monthly-view" class="hidden space-y-6">
      <!-- Employee-wise Consolidated Table -->
      <div class="bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
        <div class="px-5 py-4 border-b border-slate-200 bg-slate-50/70 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
          <div>
            <h3 class="text-base font-bold text-slate-900">Employee-Wise Consolidated Monthly Summary</h3>
            <p class="text-xs text-slate-500">Aggregated leads, sales, targets achieved, and total bonus earned across all weeks in this cycle.</p>
          </div>
          <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold">
            <i class="fa-solid fa-layer-group"></i> Multi-Week Rollup
          </span>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse">
            <thead>
              <tr class="bg-slate-100/80 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-600">
                <th class="py-3 px-4 sticky left-0 bg-slate-100 z-10 min-w-[190px]">Employee Name (ID)</th>
                <th class="py-3 px-3 text-right">Total Leads</th>
                <th class="py-3 px-3 text-right">Target TU</th>
                <th class="py-3 px-3 text-right">Target Others</th>
                <th class="py-3 px-3 text-right">Total Target</th>
                <th class="py-3 px-3 text-right text-sky-900 bg-sky-50/60">Actual TU</th>
                <th class="py-3 px-3 text-right text-sky-900 bg-sky-50/60">Actual Others</th>
                <th class="py-3 px-3 text-right">Total Actual</th>
                <th class="py-3 px-3 text-center">Weeks Achieved</th>
                <th class="py-3 px-3 text-right">Base Bonus</th>
                <th class="py-3 px-3 text-right">Extra Bonus</th>
                <th class="py-3 px-4 text-right bg-amber-50/70 text-amber-950">Total Bonus (BDT)</th>
              </tr>
            </thead>
            <tbody id="monthly-agent-body" class="divide-y divide-slate-200/80 text-sm tabular-nums"></tbody>
            <tfoot id="monthly-agent-foot" class="bg-slate-900 text-white font-semibold text-xs sm:text-sm tabular-nums"></tfoot>
          </table>
        </div>
      </div>

      <!-- Week-by-Week Breakdown + Monthly Chart -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        <div class="lg:col-span-2 bg-white rounded-2xl border border-slate-200/90 shadow-sm overflow-hidden">
          <div class="px-5 py-4 border-b border-slate-200 bg-slate-50/70">
            <h3 class="text-base font-bold text-slate-900">Week-by-Week Performance Breakdown</h3>
            <p class="text-xs text-slate-500">Click any week row to jump directly into its detailed sheet</p>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-slate-100/80 border-b border-slate-200 text-[11px] font-bold uppercase tracking-wider text-slate-600">
                  <th class="py-3 px-4">Week Period</th>
                  <th class="py-3 px-3 text-right">Leads</th>
                  <th class="py-3 px-3 text-right">Target</th>
                  <th class="py-3 px-3 text-right">Actual TU</th>
                  <th class="py-3 px-3 text-right">Actual Others</th>
                  <th class="py-3 px-3 text-center">Achieved</th>
                  <th class="py-3 px-4 text-right">Bonus Payout</th>
                </tr>
              </thead>
              <tbody id="monthly-weeks-body" class="divide-y divide-slate-200/80 text-sm tabular-nums"></tbody>
            </table>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200/90 p-5 shadow-sm flex flex-col">
          <h3 class="text-base font-bold text-slate-900 mb-1">Monthly Bonus Distribution</h3>
          <p class="text-xs text-slate-500 mb-4">Total BDT earned per employee across all weeks</p>
          <div class="relative flex-1 min-h-[250px]">
            <canvas id="monthlyBonusChart"></canvas>
          </div>
        </div>
      </div>
    </div>

  </main>

  <!-- Footer -->
  <footer class="border-t border-slate-200 bg-white py-4 mt-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-500">
      <span>&copy; 2026 <strong>Golden Tech IT</strong> — Weekly Sales Target & Bonus Tracker</span>
      <span>Data persists automatically in your browser storage • Export CSV anytime</span>
    </div>
  </footer>

  <!-- ==================== MODALS ==================== -->

  <!-- 1. Rules & Parameters Configurator Modal -->
  <div id="rules-modal" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i class="fa-solid fa-sliders text-amber-400"></i>
          <h3 class="font-bold text-base">Target Ratios & Bonus Rules</h3>
        </div>
        <button onclick="closeModal('rules-modal')" class="text-slate-400 hover:text-white cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <form id="rules-form" onsubmit="saveRules(event)" class="p-6 space-y-4">
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">TransUnion (TU) Target (%)</label>
            <input type="number" step="0.1" min="0" max="100" id="rule-tu-pct" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Others Target (%)</label>
            <input type="number" step="0.1" min="0" max="100" id="rule-others-pct" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">TU Deficit Substitution Ratio</label>
            <input type="number" step="0.1" min="0.1" id="rule-sub-ratio" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
            <p class="text-[11px] text-slate-400 mt-1">Excess Others needed per 1 missing TU</p>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Base Bonus (BDT)</label>
            <input type="number" step="1" min="0" id="rule-base-bonus" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Extra TU Sale Rate (BDT)</label>
            <input type="number" step="1" min="0" id="rule-extra-tu" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Extra Others Sale Rate (BDT)</label>
            <input type="number" step="1" min="0" id="rule-extra-others" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
        </div>

        <div class="pt-3 border-t border-slate-200 flex items-center justify-between gap-3">
          <button type="button" onclick="restoreDefaultRules()" class="text-xs font-semibold text-slate-500 hover:text-slate-800 cursor-pointer">
            Restore Default Rules
          </button>
          <div class="flex items-center gap-2">
            <button type="button" onclick="closeModal('rules-modal')" class="px-4 py-2 rounded-xl border border-slate-300 text-xs font-semibold text-slate-700 hover:bg-slate-50 cursor-pointer">
              Cancel
            </button>
            <button type="submit" class="px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold shadow-sm cursor-pointer">
              Save & Recalculate
            </button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- 2. Manage Employees Modal -->
  <div id="agents-modal" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-lg w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i class="fa-solid fa-users-gear text-sky-400"></i>
          <h3 class="font-bold text-base">Manage Employees</h3>
        </div>
        <button onclick="closeModal('agents-modal')" class="text-slate-400 hover:text-white cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <div class="p-6 space-y-5">
        <!-- Add New Employee Form -->
        <form onsubmit="addAgent(event)" class="flex flex-col sm:flex-row gap-2">
          <input type="text" id="new-agent-name" placeholder="Employee Full Name (e.g., Sajib Barua)" required class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500" />
          <input type="text" id="new-agent-id" placeholder="ID (e.g., 119)" required class="w-full sm:w-28 rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-sky-500" />
          <button type="submit" class="px-4 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold shrink-0 cursor-pointer">
            <i class="fa-solid fa-plus mr-1"></i> Add Employee
          </button>
        </form>

        <!-- Current Employees List -->
        <div class="max-h-64 overflow-y-auto divide-y divide-slate-200 border border-slate-200 rounded-xl">
          <div id="agents-list-container"></div>
        </div>

        <div class="flex justify-end">
          <button onclick="closeModal('agents-modal')" class="px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800 cursor-pointer">
            Done
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 3. Edit Week Metadata Modal -->
  <div id="edit-week-modal" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <h3 class="font-bold text-base">Edit Week Title & Date Range</h3>
        <button onclick="closeModal('edit-week-modal')" class="text-slate-400 hover:text-white cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <form onsubmit="saveWeekMeta(event)" class="p-6 space-y-4">
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Week Label</label>
          <input type="text" id="edit-week-name" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Date Range</label>
          <input type="text" id="edit-week-dates" required class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('edit-week-modal')" class="px-4 py-2 rounded-xl border border-slate-300 text-xs font-semibold text-slate-700 cursor-pointer">Cancel</button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold cursor-pointer">Save Changes</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 4. Reset Confirmation Modal -->
  <div id="reset-modal" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full shadow-2xl border border-slate-200 overflow-hidden p-6 space-y-4">
      <div class="flex items-center gap-3 text-rose-600">
        <div class="w-10 h-10 rounded-full bg-rose-100 flex items-center justify-center shrink-0">
          <i class="fa-solid fa-triangle-exclamation text-lg"></i>
        </div>
        <div>
          <h3 class="font-bold text-slate-900 text-base">Reset to Google Sheet Defaults?</h3>
          <p class="text-xs text-slate-500">This will restore the original 6 employees, December 2026 weeks, and default bonus rules.</p>
        </div>
      </div>
      <div class="flex justify-end gap-2 pt-2">
        <button onclick="closeModal('reset-modal')" class="px-4 py-2 rounded-xl border border-slate-300 text-xs font-semibold text-slate-700 hover:bg-slate-50 cursor-pointer">Cancel</button>
        <button onclick="confirmResetDefaults()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white text-xs font-bold cursor-pointer">Yes, Restore Defaults</button>
      </div>
    </div>
  </div>

  <!-- 5. Admin & View Only Access Links Modal -->
  <div id="share-modal" class="fixed inset-0 bg-slate-950/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-xl w-full shadow-2xl border border-slate-200 overflow-hidden">
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <i class="fa-solid fa-share-nodes text-amber-400"></i>
          <div>
            <h3 class="font-bold text-base">Admin & View Only Access Links</h3>
            <p class="text-[11px] text-slate-400">Share read-only links with staff or keep your full-access admin link</p>
          </div>
        </div>
        <button onclick="closeModal('share-modal')" class="text-slate-400 hover:text-white cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <div class="p-6 space-y-5">
        <!-- Current Active Role Switcher -->
        <div class="p-3.5 rounded-xl bg-slate-50 border border-slate-200 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-3">
          <div>
            <div class="text-xs font-bold uppercase tracking-wider text-slate-500">Current Session Role</div>
            <div id="modal-current-role-desc" class="text-xs text-slate-700 mt-0.5">
              You are currently in <strong>Admin Mode</strong> (full editing & management enabled).
            </div>
          </div>
          <div class="flex items-center gap-1.5 bg-white p-1 rounded-xl border border-slate-200 shrink-0">
            <button id="switch-to-admin-btn" onclick="setRoleMode('admin')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer">
              Admin
            </button>
            <button id="switch-to-view-btn" onclick="setRoleMode('view')" class="px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer">
              View Only
            </button>
          </div>
        </div>

        <!-- View Only Link Card -->
        <div class="rounded-xl border border-sky-200 bg-sky-50/50 p-4 space-y-2.5">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="w-6 h-6 rounded-lg bg-sky-600 text-white flex items-center justify-center text-xs">
                <i class="fa-solid fa-eye"></i>
              </span>
              <span class="font-bold text-sm text-slate-900">View Only Link (Read-Only)</span>
            </div>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-sky-100 text-sky-800">Safe to Share</span>
          </div>
          <p class="text-xs text-slate-600">
            Viewers can browse Year/Month/Week calendars, check targets & bonuses, and export CSVs — but cannot edit sales, change bonus rules, or add/remove employees.
          </p>
          <div class="flex items-center gap-2">
            <input id="view-only-url-input" type="text" readonly class="flex-1 rounded-xl border border-sky-300 bg-white px-3 py-2 text-xs font-mono text-slate-700 focus:outline-none" />
            <button onclick="copyAccessLink('view')" class="px-3.5 py-2 rounded-xl bg-sky-600 hover:bg-sky-700 text-white text-xs font-bold shrink-0 transition cursor-pointer">
              <i class="fa-regular fa-copy mr-1"></i> Copy
            </button>
          </div>
        </div>

        <!-- Admin Link Card -->
        <div class="rounded-xl border border-amber-300/80 bg-amber-50/50 p-4 space-y-2.5">
          <div class="flex items-center justify-between">
            <div class="flex items-center gap-2">
              <span class="w-6 h-6 rounded-lg bg-amber-500 text-slate-950 flex items-center justify-center text-xs">
                <i class="fa-solid fa-shield-halved"></i>
              </span>
              <span class="font-bold text-sm text-slate-900">Admin Link (Full Edit Access)</span>
            </div>
            <span class="text-[11px] font-semibold px-2 py-0.5 rounded-full bg-amber-200/80 text-amber-950">Restricted</span>
          </div>
          <p class="text-xs text-slate-600">
            Grants full permission to edit leads & sales, add/remove employees, adjust bonus percentages/rates, and create or reset reporting weeks.
          </p>
          <div class="flex items-center gap-2">
            <input id="admin-url-input" type="text" readonly class="flex-1 rounded-xl border border-amber-300 bg-white px-3 py-2 text-xs font-mono text-slate-700 focus:outline-none" />
            <button onclick="copyAccessLink('admin')" class="px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold shrink-0 transition cursor-pointer">
              <i class="fa-regular fa-copy mr-1"></i> Copy
            </button>
          </div>
        </div>

        <!-- Optional Include Current Period Toggle -->
        <label class="flex items-center gap-2 text-xs text-slate-600 cursor-pointer select-none">
          <input id="include-period-in-link" type="checkbox" checked onchange="populateAccessLinks()" class="rounded border-slate-300 text-amber-600 focus:ring-amber-500" />
          <span>Include currently selected week/period in generated links</span>
        </label>

        <div class="flex justify-end pt-1">
          <button onclick="closeModal('share-modal')" class="px-4 py-2 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-slate-800 cursor-pointer">
            Close
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- Application Logic -->
  <script>
    // =========================================================================
    // 1. DEFAULT DATA & BUSINESS RULES (Matches Google Sheet 100%)
    // =========================================================================
    const STORAGE_KEY = 'golden_tech_it_sales_tracker_v1';
    const ROLE_STORAGE_KEY = 'golden_tech_it_role_mode_v1';

    const MONTH_NAMES = [
      'January', 'February', 'March', 'April', 'May', 'June',
      'July', 'August', 'September', 'October', 'November', 'December'
    ];
    const MONTH_SHORT = [
      'Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
      'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'
    ];

    const DEFAULT_RULES = {
      tuPercent: 4.0,
      othersPercent: 6.0,
      substitutionRatio: 1.5,
      baseBonus: 500,
      extraTuRate: 30,
      extraOthersRate: 20
    };

    const DEFAULT_AGENTS = [
      { uid: 'ag_112', name: 'Ruisaw Marma', empId: '112' },
      { uid: 'ag_113', name: 'Kranu Ching Marma', empId: '113' },
      { uid: 'ag_115', name: 'Angkrui Marma', empId: '115' },
      { uid: 'ag_116', name: 'Usamong Marma', empId: '116' },
      { uid: 'ag_117', name: 'Nyari Muge', empId: '117' },
      { uid: 'ag_118', name: 'Paimra Marma popy', empId: '118' }
    ];

    const DEFAULT_WEEKS = [
      {
        id: 'dec_w1',
        name: 'Dec Week 1',
        dates: '06 Dec 2026 - 12 Dec 2026',
        records: {
          ag_112: { leads: 150, actualTU: 7, actualOthers: 18 },
          ag_113: { leads: 162, actualTU: 4, actualOthers: 11 },
          ag_115: { leads: 135, actualTU: 4, actualOthers: 9 },
          ag_116: { leads: 150, actualTU: 7, actualOthers: 7 },
          ag_117: { leads: 81,  actualTU: 1, actualOthers: 6 },
          ag_118: { leads: 97,  actualTU: 1, actualOthers: 4 }
        }
      },
      {
        id: 'dec_w2',
        name: 'Dec Week 2',
        dates: '13 Dec 2026 - 19 Dec 2026',
        records: {
          ag_112: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_113: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_115: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_116: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_117: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_118: { leads: 0, actualTU: 0, actualOthers: 0 }
        }
      },
      {
        id: 'dec_w3',
        name: 'Dec Week 3',
        dates: '20 Dec 2026 - 26 Dec 2026',
        records: {
          ag_112: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_113: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_115: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_116: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_117: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_118: { leads: 0, actualTU: 0, actualOthers: 0 }
        }
      },
      {
        id: 'dec_w4',
        name: 'Dec Week 4',
        dates: '27 Dec 2026 - 02 Jan 2027',
        records: {
          ag_112: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_113: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_115: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_116: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_117: { leads: 0, actualTU: 0, actualOthers: 0 },
          ag_118: { leads: 0, actualTU: 0, actualOthers: 0 }
        }
      }
    ];

    // Application State
    let state = {
      rules: JSON.parse(JSON.stringify(DEFAULT_RULES)),
      agents: JSON.parse(JSON.stringify(DEFAULT_AGENTS)),
      weeks: JSON.parse(JSON.stringify(DEFAULT_WEEKS)),
      activeTab: 'dec_w1', // week id or 'monthly_summary'
      calendarCollapsed: false
    };

    let currentRole = 'admin'; // 'admin' | 'view'
    let currentLang = 'bn'; // 'bn' | 'en'
    let calYear = 2026;
    let calMonth = 11; // 0-indexed (11 = December)

    const I18N = {
      bn: {
        langBtn: 'English',
        portalBadge: 'সেলস ও বোনাস পোর্টাল',
        subtitle: 'সাপ্তাহিক টার্গেট হিসাব ও ইনসেন্টিভ ম্যানেজমেন্ট',
        adminMode: 'অ্যাডমিন মোড',
        viewOnlyMode: 'ভিউ অনলি',
        accessLinks: 'অ্যাক্সেস লিংক',
        rulesAndBonus: 'নিয়ম ও বোনাস',
        employeesBtn: 'কর্মী তালিকা',
        exportCsv: 'CSV এক্সপোর্ট',
        calendarSelector: 'ক্যালেন্ডার সিলেক্টর',
        newWeek: 'নতুন সপ্তাহ',
        viewBannerStrong: 'ভিউ অনলি মোড চালু আছে:',
        viewBannerText: 'ডাটা এডিট, নিয়ম পরিবর্তন, কর্মী যোগ/বাদ এবং পিরিয়ড রিসেট লক করা আছে। আপনি ক্যালেন্ডার দেখতে, টার্গেট/বোনাস চেক করতে এবং CSV এক্সপোর্ট করতে পারবেন।',
        adminAccessBtn: 'অ্যাডমিন অ্যাক্সেস / লিংক',
        calHeading: 'বছর, মাস ও সপ্তাহ ক্যালেন্ডার নেভিগেটর',
        calSub: 'যেকোনো বছর, মাস ও সপ্তাহ বেছে নিয়ে পিরিয়ড পরিবর্তন করুন বা পুরনো ডাটা ঠিক রেখে নতুন সপ্তাহ চালু করুন।',
        jumpToday: 'আজকের পিরিয়ডে যান (ডিসেম্বর ২০২৬)',
        yearLabel: 'বছর',
        monthLabel: 'মাস',
        weekInMonthLabel: 'নির্বাচিত মাসের সপ্তাহ / ভিউ',
        weekPrefix: 'সপ্তাহ',
        summaryPill: 'সামারি',
        rollupSub: 'মাসিক হিসাব',
        activeWeekBtn: 'সক্রিয় পিরিয়ড',
        rollupActiveBtn: 'সামারি চালু',
        startWeek1Btn: '+ সপ্তাহ ১ শুরু করুন',
        calClickHint: 'যেকোনো দিন বা সপ্তাহে ক্লিক করে সেই সপ্তাহের শিট খুলুন।',
        weeksInitializedSuffix: 'সপ্তাহ চালু আছে',
        savedLocally: 'লোকালি সেভ হয়েছে',
        editDatesBtn: 'সপ্তাহের তারিখ এডিট',
        zeroOutBtn: 'সপ্তাহ শূন্য করুন',
        kpiLeadsTitle: 'বরাদ্দকৃত লিড',
        kpiLeadsUnit: 'মোট লিড',
        kpiAvgLeads: 'কর্মী প্রতি গড়:',
        kpiSalesTitle: 'প্রকৃত বনাম টার্গেট সেলস',
        kpiSalesTargetSuffix: 'টার্গেট',
        kpiAchievedTitle: 'টার্গেট অর্জন',
        kpiQualRate: 'অর্জনের হার:',
        kpiBonusTitle: 'মোট বোনাস প্রদান',
        kpiBasePrefix: 'বেস:',
        kpiExtraPrefix: 'এক্সট্রা:',
        tableTitle: 'কর্মীদের পারফরম্যান্স ও বোনাস শিট',
        tableDesc: 'নিচে <strong>লিড</strong>, <strong>প্রকৃত TU</strong> অথবা <strong>প্রকৃত Others</strong> এডিট করুন — টার্গেট ও বোনাস স্বয়ংক্রিয়ভাবে আপডেট হবে।',
        achievedLegend: 'অর্জিত',
        notAchievedLegend: 'অর্জিত নয়',
        thEmpName: 'কর্মীর নাম (আইডি)',
        thLeads: 'বরাদ্দকৃত লিড',
        thTargetTU: 'টার্গেট TU',
        thTargetOthers: 'টার্গেট Others',
        thTotalTarget: 'মোট টার্গেট',
        thActualTU: 'প্রকৃত TU',
        thActualOthers: 'প্রকৃত Others',
        thTotalActual: 'মোট প্রকৃত সেলস',
        thStatusInsight: 'টার্গেট স্ট্যাটাস ও বিবরণ',
        thExtraTU: 'এক্সট্রা TU',
        thExtraOthers: 'নেট এক্সট্রা Others',
        thBaseBonus: 'বেস বোনাস',
        thExtraBonus: 'এক্সট্রা বোনাস',
        thTotalBonus: 'মোট বোনাস',
        achievedBadge: 'অর্জিত',
        notAchievedBadge: 'অর্জিত নয়',
        totalSummaryRow: 'মোট / সারসংক্ষেপ',
        achievedCountSuffix: 'অর্জিত',
        chartTitle: 'কর্মী অনুযায়ী টার্গেট বনাম প্রকৃত সেলস',
        chartSub: 'মোট টার্গেটের সাথে প্রকৃত TU ও Others সেলসের তুলনা',
        rulesCardTitle: 'বোনাস ও সাবস্টিটিউশন নিয়ম',
        rulesCardIntro: 'বোনাস পেতে প্রতিটি কর্মীকে উভয় ক্যাটাগরির টার্গেট পূরণ করতে হবে। TransUnion (TU) কম হলে অতিরিক্ত Others সেলস দিয়ে ঘাটতি পূরণ করা যাবে:',
        exCardTitle: 'উদাহরণ (সাবস্টিটিউশন)',
        exCardBody: 'টার্গেট TU <strong>৬.০</strong> (প্রকৃত <strong>৫.০</strong> &rarr; ঘাটতি ১.০) এবং টার্গেট Others <strong>৯.০</strong> হলে, ১.০ TU ঘাটতি পূরণ করে <strong>৫০০ টাকা</strong> বেস বোনাস পেতে অতিরিক্ত <strong>১.৫</strong> Others সেলস (মোট ১০.৫) লাগবে।',
        monthlyEmpTitle: 'কর্মী অনুযায়ী একীভূত মাসিক সারসংক্ষেপ',
        monthlyEmpDesc: 'এই মাসের সব সপ্তাহের মোট লিড, সেলস, অর্জিত টার্গেট ও বোনাসের হিসাব।',
        multiWeekPill: 'মাল্টি-উইক সামারি',
        mThWeeksAchieved: 'অর্জিত সপ্তাহ',
        monthlyWeeksTitle: 'সপ্তাহভিত্তিক পারফরম্যান্স ব্রেকডাউন',
        monthlyWeeksDesc: 'বিস্তারিত শিট দেখতে যেকোনো সপ্তাহের সারিতে ক্লিক করুন',
        mWThPeriod: 'সপ্তাহ পিরিয়ড',
        mWThLeads: 'লিড',
        mWThTarget: 'টার্গেট',
        mWThActTU: 'প্রকৃত TU',
        mWThActOthers: 'প্রকৃত Others',
        mWThAchieved: 'অর্জিত',
        mWThBonus: 'বোনাস প্রদান',
        monthlyChartTitle: 'মাসিক বোনাস বণ্টন',
        monthlyChartSub: 'সব সপ্তাহ মিলিয়ে কর্মী প্রতি মোট প্রাপ্ত টাকা (BDT)',
        footerLeft: '&copy; ২০২৬ <strong>Golden Tech IT</strong> — সাপ্তাহিক সেলস টার্গেট ও বোনাস ট্র্যাকার',
        footerRight: 'ব্রাউজারে স্বয়ংক্রিয়ভাবে সেভ হয় • যেকোনো সময় CSV এক্সপোর্ট করুন',
        rulesModalTitle: 'টার্গেট রেশিও ও বোনাস নিয়মাবলি',
        ruleTuPctLabel: 'TransUnion (TU) টার্গেট (%)',
        ruleOthersPctLabel: 'Others টার্গেট (%)',
        ruleSubRatioLabel: 'TU ঘাটতি সাবস্টিটিউশন রেশিও',
        ruleSubRatioHint: '১টি কম TU-এর বিপরীতে প্রয়োজনীয় অতিরিক্ত Others',
        ruleBaseBonusLabel: 'বেস বোনাস (BDT)',
        ruleExtraTuLabel: 'অতিরিক্ত TU সেল রেট (BDT)',
        ruleExtraOthersLabel: 'অতিরিক্ত Others সেল রেট (BDT)',
        restoreDefaultRulesBtn: 'ডিফল্ট নিয়ম ফিরিয়ে আনুন',
        cancelBtn: 'বাতিল',
        saveRecalcBtn: 'সেভ ও পুনরায় হিসাব করুন',
        empModalTitle: 'কর্মী ব্যবস্থাপনা (Employees)',
        newEmpNamePh: 'কর্মীর পুরো নাম (যেমন: Sajib Barua)',
        newEmpIdPh: 'আইডি (যেমন: 119)',
        addEmpBtn: 'কর্মী যোগ করুন',
        doneBtn: 'সম্পন্ন',
        editWeekModalTitle: 'সপ্তাহের নাম ও তারিখ এডিট করুন',
        editWeekNameLabel: 'সপ্তাহের নাম',
        editWeekDatesLabel: 'তারিখের পরিসীমা',
        saveChangesBtn: 'পরিবর্তন সেভ করুন',
        resetModalTitle: 'গুগল শিটের ডিফল্ট ডাটা রিসেট করবেন?',
        resetModalDesc: 'এতে ৬ জন কর্মী, ডিসেম্বর ২০২৬-এর সপ্তাহগুলো এবং ডিফল্ট বোনাস নিয়ম পুনরায় সেট হবে।',
        confirmResetBtn: 'হ্যাঁ, ডিফল্ট ফিরিয়ে আনুন',
        shareModalTitle: 'অ্যাডমিন ও ভিউ অনলি অ্যাক্সেস লিংক',
        shareModalSub: 'কর্মীদের সাথে রিড-অনলি লিংক শেয়ার করুন অথবা নিজের অ্যাডমিন লিংক রাখুন',
        currentRoleLabel: 'বর্তমান সেশন রোল',
        adminRoleDesc: 'আপনি বর্তমানে <strong>অ্যাডমিন মোডে</strong> আছেন (সব এডিট ও ম্যানেজমেন্ট চালু আছে)।',
        viewRoleDesc: 'আপনি বর্তমানে <strong>ভিউ অনলি মোডে</strong> আছেন (শুধুমাত্র দেখার অনুমতি চালু আছে)।',
        viewLinkTitle: 'ভিউ অনলি লিংক (শুধুমাত্র দেখার জন্য)',
        safeToShareBadge: 'শেয়ার করার জন্য নিরাপদ',
        viewLinkDesc: 'ভিউয়াররা বছর/মাস/সপ্তাহের ক্যালেন্ডার দেখতে ও CSV এক্সপোর্ট করতে পারবেন, কিন্তু সেলস এডিট, নিয়ম পরিবর্তন বা কর্মী যোগ/বাদ দিতে পারবেন না।',
        adminLinkTitle: 'অ্যাডমিন লিংক (সম্পূর্ণ এডিট অ্যাক্সেস)',
        restrictedBadge: 'সংরক্ষিত',
        adminLinkDesc: 'লিড ও সেলস এডিট, কর্মী যোগ/বাদ, বোনাস রেট পরিবর্তন এবং নতুন সপ্তাহ তৈরি বা রিসেট করার পূর্ণ অনুমতি দেয়।',
        copyBtn: 'কপি',
        includePeriodCheck: 'তৈরিকৃত লিংকে বর্তমান নির্বাচিত সপ্তাহ/পিরিয়ড যুক্ত করুন',
        closeBtn: 'বন্ধ করুন'
      },
      en: {
        langBtn: 'বাংলা',
        portalBadge: 'Sales & Bonus Portal',
        subtitle: 'Weekly Target Calculation & Incentive Management',
        adminMode: 'Admin Mode',
        viewOnlyMode: 'View Only',
        accessLinks: 'Access Links',
        rulesAndBonus: 'Rules & Bonus',
        employeesBtn: 'Employees',
        exportCsv: 'Export CSV',
        calendarSelector: 'Calendar Selector',
        newWeek: 'New Week',
        viewBannerStrong: 'View Only Mode Active:',
        viewBannerText: 'Data editing, rule updates, employee changes, and period resets are locked. You can browse calendars, inspect targets/bonuses, and export CSVs.',
        adminAccessBtn: 'Admin Access / Links',
        calHeading: 'Year, Month & Week Calendar Navigator',
        calSub: 'Select any Year, Month, and Week to jump between periods or initialize new reporting weeks without losing history.',
        jumpToday: 'Jump to Today (Dec 2026)',
        yearLabel: 'Year',
        monthLabel: 'Month',
        weekInMonthLabel: 'Week / View in Selected Month',
        weekPrefix: 'Week',
        summaryPill: 'Summary',
        rollupSub: 'Rollup',
        activeWeekBtn: 'Active Period',
        rollupActiveBtn: 'Rollup Active',
        startWeek1Btn: '+ Start Week 1',
        calClickHint: 'Click any day or week row to select and load that week\'s sheet.',
        weeksInitializedSuffix: 'weeks initialized',
        savedLocally: 'Saved locally',
        editDatesBtn: 'Edit Week Dates',
        zeroOutBtn: 'Zero Out Week',
        kpiLeadsTitle: 'Leads Assigned',
        kpiLeadsUnit: 'total leads',
        kpiAvgLeads: 'Avg per employee:',
        kpiSalesTitle: 'Actual vs Target Sales',
        kpiSalesTargetSuffix: 'target',
        kpiAchievedTitle: 'Targets Achieved',
        kpiQualRate: 'Qualification rate:',
        kpiBonusTitle: 'Total Bonus Payout',
        kpiBasePrefix: 'Base:',
        kpiExtraPrefix: 'Extra:',
        tableTitle: 'Employee Performance & Bonus Sheet',
        tableDesc: 'Edit <strong>Leads</strong>, <strong>Actual TU</strong>, or <strong>Actual Others</strong> directly below — targets & bonuses update automatically.',
        achievedLegend: 'Achieved',
        notAchievedLegend: 'Not Achieved',
        thEmpName: 'Employee Name (ID)',
        thLeads: 'Leads Assigned',
        thTargetTU: 'Target TU',
        thTargetOthers: 'Target Others',
        thTotalTarget: 'Total Target',
        thActualTU: 'Actual TU',
        thActualOthers: 'Actual Others',
        thTotalActual: 'Total Actual',
        thStatusInsight: 'Target Status & Insight',
        thExtraTU: 'Extra TU',
        thExtraOthers: 'Extra Others',
        thBaseBonus: 'Base Bonus',
        thExtraBonus: 'Extra Bonus',
        thTotalBonus: 'Total Bonus',
        achievedBadge: 'Achieved',
        notAchievedBadge: 'Not Achieved',
        totalSummaryRow: 'Total / Summary',
        achievedCountSuffix: 'Achieved',
        chartTitle: 'Target vs. Actual Sales by Employee',
        chartSub: 'Comparison of required total target against actual TU & Others sales',
        rulesCardTitle: 'Bonus & Substitution Rules',
        rulesCardIntro: 'Every employee must achieve both category targets to unlock bonuses. If TransUnion (TU) falls short, surplus Others sales can cover the gap:',
        exCardTitle: 'Example (Substitution)',
        exCardBody: 'If Target TU is <strong>6.0</strong> (Actual <strong>5.0</strong> &rarr; deficit 1.0) and Target Others is <strong>9.0</strong>, the employee needs <strong>1.5</strong> extra Others (10.5 total) to cover the 1.0 TU deficit and still earn the <strong>500 BDT</strong> base bonus.',
        monthlyEmpTitle: 'Employee-Wise Consolidated Monthly Summary',
        monthlyEmpDesc: 'Aggregated leads, sales, targets achieved, and total bonus earned across all weeks in this cycle.',
        multiWeekPill: 'Multi-Week Rollup',
        mThWeeksAchieved: 'Weeks Achieved',
        monthlyWeeksTitle: 'Week-by-Week Performance Breakdown',
        monthlyWeeksDesc: 'Click any week row to jump directly into its detailed sheet',
        mWThPeriod: 'Week Period',
        mWThLeads: 'Leads',
        mWThTarget: 'Target',
        mWThActTU: 'Actual TU',
        mWThActOthers: 'Actual Others',
        mWThAchieved: 'Achieved',
        mWThBonus: 'Bonus Payout',
        monthlyChartTitle: 'Monthly Bonus Distribution',
        monthlyChartSub: 'Total BDT earned per employee across all weeks',
        footerLeft: '&copy; 2026 <strong>Golden Tech IT</strong> — Weekly Sales Target & Bonus Tracker',
        footerRight: 'Data persists automatically in your browser storage • Export CSV anytime',
        rulesModalTitle: 'Target Ratios & Bonus Rules',
        ruleTuPctLabel: 'TransUnion (TU) Target (%)',
        ruleOthersPctLabel: 'Others Target (%)',
        ruleSubRatioLabel: 'TU Deficit Substitution Ratio',
        ruleSubRatioHint: 'Excess Others needed per 1 missing TU',
        ruleBaseBonusLabel: 'Base Bonus (BDT)',
        ruleExtraTuLabel: 'Extra TU Sale Rate (BDT)',
        ruleExtraOthersLabel: 'Extra Others Sale Rate (BDT)',
        restoreDefaultRulesBtn: 'Restore Default Rules',
        cancelBtn: 'Cancel',
        saveRecalcBtn: 'Save & Recalculate',
        empModalTitle: 'Manage Employees',
        newEmpNamePh: 'Employee Full Name (e.g., Sajib Barua)',
        newEmpIdPh: 'ID (e.g., 119)',
        addEmpBtn: 'Add Employee',
        doneBtn: 'Done',
        editWeekModalTitle: 'Edit Week Title & Date Range',
        editWeekNameLabel: 'Week Label',
        editWeekDatesLabel: 'Date Range',
        saveChangesBtn: 'Save Changes',
        resetModalTitle: 'Reset to Google Sheet Defaults?',
        resetModalDesc: 'This will restore the original 6 employees, December 2026 weeks, and default bonus rules.',
        confirmResetBtn: 'Yes, Restore Defaults',
        shareModalTitle: 'Admin & View Only Access Links',
        shareModalSub: 'Share read-only links with staff or keep your full-access admin link',
        currentRoleLabel: 'Current Session Role',
        adminRoleDesc: 'You are currently in <strong>Admin Mode</strong> (full editing &amp; management enabled).',
        viewRoleDesc: 'You are currently in <strong>View Only Mode</strong> (read-only access active).',
        viewLinkTitle: 'View Only Link (Read-Only)',
        safeToShareBadge: 'Safe to Share',
        viewLinkDesc: 'Viewers can browse Year/Month/Week calendars, check targets &amp; bonuses, and export CSVs — but cannot edit sales, change bonus rules, or add/remove employees.',
        adminLinkTitle: 'Admin Link (Full Edit Access)',
        restrictedBadge: 'Restricted',
        adminLinkDesc: 'Grants full permission to edit leads &amp; sales, add/remove employees, adjust bonus percentages/rates, and create or reset reporting weeks.',
        copyBtn: 'Copy',
        includePeriodCheck: 'Include currently selected week/period in generated links',
        closeBtn: 'Close'
      }
    };

    function t(key) {
      return (I18N[currentLang] && I18N[currentLang][key]) || I18N.en[key] || key;
    }

    function toggleLanguage() {
      currentLang = currentLang === 'bn' ? 'en' : 'bn';
      try {
        localStorage.setItem('golden_tech_it_lang_v1', currentLang);
        document.documentElement.lang = currentLang;
      } catch (err) {
        // Ignore storage error
      }
      applyStaticTranslations();
      renderAll();
      showToast(currentLang === 'bn' ? 'বাংলা ভাষা চালু করা হয়েছে' : 'Switched to English');
    }

    function applyStaticTranslations() {
      const langLabel = document.getElementById('lang-label');
      if (langLabel) langLabel.textContent = t('langBtn');

      const setText = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.textContent = val;
      };
      const setHtml = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.innerHTML = val;
      };
      const setPh = (id, val) => {
        const el = document.getElementById(id);
        if (el) el.placeholder = val;
      };

      // Header & Banner
      setText('portal-badge', t('portalBadge'));
      setText('header-subtitle', t('subtitle'));
      setText('access-links-label', t('accessLinks'));
      setText('rules-btn-label', t('rulesAndBonus'));
      setText('employees-btn-label', t('employeesBtn'));
      setText('export-csv-label', t('exportCsv'));
      setText('cal-selector-label', t('calendarSelector'));
      setText('new-week-label', t('newWeek'));
      setText('view-banner-strong', t('viewBannerStrong'));
      setText('view-banner-text', t('viewBannerText'));
      setText('admin-access-btn-label', t('adminAccessBtn'));

      // Calendar section
      setText('cal-heading', t('calHeading'));
      setText('cal-sub', t('calSub'));
      setText('jump-today-label', t('jumpToday'));
      setText('cal-year-label', t('yearLabel'));
      setText('cal-month-label', t('monthLabel'));
      setText('cal-week-label', t('weekInMonthLabel'));
      setText('cal-click-hint', t('calClickHint'));
      setText('autosave-badge-text', t('savedLocally'));
      setText('edit-dates-label', t('editDatesBtn'));
      setText('zero-out-label', t('zeroOutBtn'));

      // KPIs
      setText('kpi-leads-title', t('kpiLeadsTitle'));
      setText('kpi-leads-unit', t('kpiLeadsUnit'));
      setText('kpi-avg-leads-label', t('kpiAvgLeads'));
      setText('kpi-sales-title', t('kpiSalesTitle'));
      setText('kpi-sales-target-suffix', t('kpiSalesTargetSuffix'));
      setText('kpi-achieved-title', t('kpiAchievedTitle'));
      setText('kpi-qual-rate-label', t('kpiQualRate'));
      setText('kpi-bonus-title', t('kpiBonusTitle'));

      // Weekly table & chart
      setText('weekly-table-title', t('tableTitle'));
      setHtml('weekly-table-desc', t('tableDesc'));
      setText('legend-achieved', t('achievedLegend'));
      setText('legend-not-achieved', t('notAchievedLegend'));
      setText('th-emp-name', t('thEmpName'));
      setText('th-leads', t('thLeads'));
      setText('th-target-tu', t('thTargetTU'));
      setText('th-target-others', t('thTargetOthers'));
      setText('th-total-target', t('thTotalTarget'));
      setText('th-actual-tu', t('thActualTU'));
      setText('th-actual-others', t('thActualOthers'));
      setText('th-total-actual', t('thTotalActual'));
      setText('th-status-insight', t('thStatusInsight'));
      setText('th-extra-tu', t('thExtraTU'));
      setText('th-extra-others', t('thExtraOthers'));
      setText('th-base-bonus', t('thBaseBonus'));
      setText('th-extra-bonus', t('thExtraBonus'));
      setText('th-total-bonus', t('thTotalBonus'));
      setText('weekly-chart-title', t('chartTitle'));
      setText('weekly-chart-sub', t('chartSub'));
      setText('rules-card-title', t('rulesCardTitle'));
      setText('rules-card-intro', t('rulesCardIntro'));
      setText('ex-card-title', t('exCardTitle'));
      setHtml('ex-card-body', t('exCardBody'));

      // Monthly summary
      setText('monthly-emp-title', t('monthlyEmpTitle'));
      setText('monthly-emp-desc', t('monthlyEmpDesc'));
      setText('multi-week-pill', t('multiWeekPill'));
      setText('m-th-weeks-achieved', t('mThWeeksAchieved'));
      setText('monthly-weeks-title', t('monthlyWeeksTitle'));
      setText('monthly-weeks-desc', t('monthlyWeeksDesc'));
      setText('m-wth-period', t('mWThPeriod'));
      setText('m-wth-leads', t('mWThLeads'));
      setText('m-wth-target', t('mWThTarget'));
      setText('m-wth-act-tu', t('mWThActTU'));
      setText('m-wth-act-others', t('mWThActOthers'));
      setText('m-wth-achieved', t('mWThAchieved'));
      setText('m-wth-bonus', t('mWThBonus'));
      setText('monthly-chart-title', t('monthlyChartTitle'));
      setText('monthly-chart-sub', t('monthlyChartSub'));

      // Footer
      setHtml('footer-left', t('footerLeft'));
      setText('footer-right', t('footerRight'));

      // Modals
      setText('rules-modal-title', t('rulesModalTitle'));
      setText('rule-tu-pct-label', t('ruleTuPctLabel'));
      setText('rule-others-pct-label', t('ruleOthersPctLabel'));
      setText('rule-sub-ratio-label', t('ruleSubRatioLabel'));
      setText('rule-sub-ratio-hint', t('ruleSubRatioHint'));
      setText('rule-base-bonus-label', t('ruleBaseBonusLabel'));
      setText('rule-extra-tu-label', t('ruleExtraTuLabel'));
      setText('rule-extra-others-label', t('ruleExtraOthersLabel'));
      setText('restore-default-rules-btn', t('restoreDefaultRulesBtn'));
      setText('rules-cancel-btn', t('cancelBtn'));
      setText('save-recalc-btn', t('saveRecalcBtn'));

      setText('emp-modal-title', t('empModalTitle'));
      setPh('new-agent-name', t('newEmpNamePh'));
      setPh('new-agent-id', t('newEmpIdPh'));
      setText('add-emp-btn-label', t('addEmpBtn'));
      setText('emp-done-btn', t('doneBtn'));

      setText('edit-week-modal-title', t('editWeekModalTitle'));
      setText('edit-week-name-label', t('editWeekNameLabel'));
      setText('edit-week-dates-label', t('editWeekDatesLabel'));
      setText('edit-week-cancel-btn', t('cancelBtn'));
      setText('save-week-changes-btn', t('saveChangesBtn'));

      setText('reset-modal-title', t('resetModalTitle'));
      setText('reset-modal-desc', t('resetModalDesc'));
      setText('reset-cancel-btn', t('cancelBtn'));
      setText('confirm-reset-btn', t('confirmResetBtn'));

      setText('share-modal-title', t('shareModalTitle'));
      setText('share-modal-sub', t('shareModalSub'));
      setText('current-role-label', t('currentRoleLabel'));
      setText('view-link-title', t('viewLinkTitle'));
      setText('safe-to-share-badge', t('safeToShareBadge'));
      setHtml('view-link-desc', t('viewLinkDesc'));
      setText('admin-link-title', t('adminLinkTitle'));
      setText('restricted-badge', t('restrictedBadge'));
      setHtml('admin-link-desc', t('adminLinkDesc'));
      setText('copy-view-link-label', t('copyBtn'));
      setText('copy-admin-link-label', t('copyBtn'));
      setText('include-period-label', t('includePeriodCheck'));
      setText('share-close-btn', t('closeBtn'));
    }

    let salesChartInstance = null;
    let monthlyBonusChartInstance = null;

// =========================================================================
// 2. CORE CALCULATION ENGINE
// =========================================================================
    // 2. CORE CALCULATION ENGINE
    // =========================================================================
    function calculateAgentMetrics(record, rules) {
      const EPSILON = 1e-9;
      const leads = Math.max(0, Number(record?.leads) || 0);
      const actualTU = Math.max(0, Number(record?.actualTU) || 0);
      const actualOthers = Math.max(0, Number(record?.actualOthers) || 0);

      const targetTU = leads * (rules.tuPercent / 100);
      const targetOthers = leads * (rules.othersPercent / 100);
      const totalTarget = targetTU + targetOthers;
      const totalActual = actualTU + actualOthers;

      // Deficit & Substitution Logic
      const tuDeficit = Math.max(0, targetTU - actualTU);
      const excessOthersRaw = Math.max(0, actualOthers - targetOthers);
      const othersNeededForDeficit = tuDeficit * rules.substitutionRatio;

      // Achieved condition:
      // 1) Must have assigned leads > 0
      // 2) Must meet or exceed Target Others
      // 3) Actual TU + (excess Others / substitutionRatio) >= Target TU
      const effectiveTU = actualTU + (excessOthersRaw / rules.substitutionRatio);
      const achieved =
        leads > 0 &&
        (actualOthers + EPSILON >= targetOthers) &&
        (effectiveTU + EPSILON >= targetTU);

      // Extra Sales & Bonus Breakdown
      let extraTU = 0;
      let extraOthers = 0;
      let baseBonus = 0;
      let extraBonus = 0;
      let totalBonus = 0;

      if (achieved) {
        baseBonus = rules.baseBonus;
        extraTU = Math.max(0, actualTU - targetTU);
        extraOthers = Math.max(0, excessOthersRaw - othersNeededForDeficit);
        extraBonus = (extraTU * rules.extraTuRate) + (extraOthers * rules.extraOthersRate);
        totalBonus = baseBonus + extraBonus;
      }

      // Generate human-readable status insight
      let insight = '';
      let insightType = 'neutral'; // 'success' | 'sub' | 'miss' | 'empty'

      if (leads === 0) {
        insight = 'No leads assigned yet';
        insightType = 'empty';
      } else if (achieved) {
        if (tuDeficit > EPSILON) {
          insight = `Covered ${fmt(tuDeficit)} TU gap using ${fmt(othersNeededForDeficit)} Others`;
          insightType = 'sub';
        } else {
          insight = 'All targets met directly';
          insightType = 'success';
        }
      } else {
        const missingOthers = Math.max(0, targetOthers - actualOthers);
        const remainingTUGap = Math.max(0, targetTU - effectiveTU);
        const parts = [];
        if (missingOthers > EPSILON) parts.push(`${fmt(missingOthers)} Others`);
        if (remainingTUGap > EPSILON) {
          const altOthers = remainingTUGap * rules.substitutionRatio;
          parts.push(`${fmt(remainingTUGap)} TU (or ${fmt(altOthers)} Others)`);
        }
        insight = `Short by ${parts.join(' & ')}`;
        insightType = 'miss';
      }

      return {
        leads,
        targetTU,
        targetOthers,
        totalTarget,
        actualTU,
        actualOthers,
        totalActual,
        tuDeficit,
        othersNeededForDeficit,
        achieved,
        extraTU,
        extraOthers,
        baseBonus,
        extraBonus,
        totalBonus,
        insight,
        insightType
      };
    }

    function fmt(num, maxDecimals = 2) {
      if (Math.abs(num) < 1e-9) return '0';
      return Number(num.toFixed(maxDecimals)).toString();
    }

    function fmtMoney(num) {
      return Math.round(num).toLocaleString('en-US');
    }

    // =========================================================================
    // 2B. ROLE PERMISSIONS & CALENDAR DATE HELPERS
    // =========================================================================
    function isAdmin() {
      return currentRole === 'admin';
    }

    function detectInitialRole() {
      try {
        const params = new URLSearchParams(window.location.search);
        const paramRole = (params.get('role') || '').toLowerCase();
        if (paramRole === 'view' || paramRole === 'viewer' || paramRole === 'readonly') {
          currentRole = 'view';
          localStorage.setItem(ROLE_STORAGE_KEY, 'view');
          return;
        }
        if (paramRole === 'admin') {
          currentRole = 'admin';
          localStorage.setItem(ROLE_STORAGE_KEY, 'admin');
          return;
        }
        const savedRole = localStorage.getItem(ROLE_STORAGE_KEY);
        if (savedRole === 'view' || savedRole === 'admin') {
          currentRole = savedRole;
        }
      } catch (err) {
        currentRole = 'admin';
      }
    }

    function setRoleMode(role) {
      currentRole = role === 'view' ? 'view' : 'admin';
      try {
        localStorage.setItem(ROLE_STORAGE_KEY, currentRole);
        const url = new URL(window.location.href);
        url.searchParams.set('role', currentRole);
        window.history.replaceState({}, '', url.toString());
      } catch (err) {
        // Ignore history restrictions in sandboxed frames
      }
      applyRoleUIState();
      renderAll();
      showToast(
        currentRole === 'admin' ? 'Switched to Admin Mode (Editing Enabled)' : 'Switched to View Only Mode (Read-Only)',
        currentRole === 'admin' ? 'success' : 'info'
      );
    }

    function toggleRoleMode() {
      setRoleMode(currentRole === 'admin' ? 'view' : 'admin');
    }

    function applyRoleUIState() {
      const adminMode = isAdmin();
      const badgeBtn = document.getElementById('role-toggle-btn');
      const roleIcon = document.getElementById('role-icon');
      const roleLabel = document.getElementById('role-label');
      const banner = document.getElementById('view-only-banner');

      if (badgeBtn && roleIcon && roleLabel) {
        if (adminMode) {
          badgeBtn.className = 'inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold border transition cursor-pointer bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border-emerald-500/30';
          roleIcon.className = 'fa-solid fa-shield-halved text-emerald-400';
          roleLabel.textContent = 'Admin Mode';
        } else {
          badgeBtn.className = 'inline-flex items-center gap-1.5 px-3 py-2 rounded-lg text-xs sm:text-sm font-semibold border transition cursor-pointer bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border-amber-500/40';
          roleIcon.className = 'fa-solid fa-eye text-amber-300';
          roleLabel.textContent = 'View Only';
        }
      }

      if (banner) {
        banner.classList.toggle('hidden', adminMode);
      }

      document.querySelectorAll('.admin-only').forEach(el => {
        el.classList.toggle('hidden', !adminMode);
      });
    }

    function formatShortDate(dateObj) {
      const dd = String(dateObj.getDate()).padStart(2, '0');
      const mmm = MONTH_SHORT[dateObj.getMonth()];
      const yyyy = dateObj.getFullYear();
      return `${dd} ${mmm} ${yyyy}`;
    }

    // Computes standard 7-day Sunday-to-Saturday week ranges for a given Year & Month
    // Aligned with Dec 2026 (06 Dec - 12 Dec, 13 Dec - 19 Dec, 20 Dec - 26 Dec, 27 Dec - 02 Jan)
    function getMonthWeekRanges(year, monthIndex) {
      if (year === 2026 && monthIndex === 11) {
        return [
          { weekNum: 1, start: new Date(2026, 11, 6),  end: new Date(2026, 11, 12), label: '06 Dec 2026 - 12 Dec 2026' },
          { weekNum: 2, start: new Date(2026, 11, 13), end: new Date(2026, 11, 19), label: '13 Dec 2026 - 19 Dec 2026' },
          { weekNum: 3, start: new Date(2026, 11, 20), end: new Date(2026, 11, 26), label: '20 Dec 2026 - 26 Dec 2026' },
          { weekNum: 4, start: new Date(2026, 11, 27), end: new Date(2027, 0, 2),   label: '27 Dec 2026 - 02 Jan 2027' }
        ];
      }

      // Find the first Sunday of the month (or 1st if month starts on Sunday)
      const firstOfMonth = new Date(year, monthIndex, 1);
      const dayOfWeek = firstOfMonth.getDay(); // 0 = Sunday
      const firstSundayDay = dayOfWeek === 0 ? 1 : (1 + (7 - dayOfWeek));

      const ranges = [];
      let w = 1;
      let cursor = new Date(year, monthIndex, firstSundayDay);

      // Generate all Sunday-Saturday weeks whose start date falls inside this month
      while (cursor.getMonth() === monthIndex) {
        const start = new Date(cursor.getFullYear(), cursor.getMonth(), cursor.getDate());
        const end = new Date(start.getFullYear(), start.getMonth(), start.getDate() + 6);
        ranges.push({
          weekNum: w,
          start,
          end,
          label: `${formatShortDate(start)} - ${formatShortDate(end)}`
        });
        w++;
        cursor = new Date(start.getFullYear(), start.getMonth(), start.getDate() + 7);
      }

      return ranges;
    }

    function parseWeekEndDate(dateRangeStr) {
      if (!dateRangeStr || !dateRangeStr.includes('-')) return null;
      const endPart = dateRangeStr.split('-')[1].trim();
      const parts = endPart.split(/\s+/);
      if (parts.length !== 3) return null;
      const day = parseInt(parts[0], 10);
      const monIdx = MONTH_SHORT.findIndex(m => m.toLowerCase() === parts[1].toLowerCase());
      const yr = parseInt(parts[2], 10);
      if (isNaN(day) || monIdx < 0 || isNaN(yr)) return null;
      return new Date(yr, monIdx, day);
    }

    function findMatchingWeekRecord(year, monthIndex, weekNum) {
      if (year === 2026 && monthIndex === 11) {
        const sheetWeek = state.weeks.find(w => w.id === `dec_w${weekNum}`);
        if (sheetWeek) return sheetWeek;
      }
      const expectedId = `wk_${year}_${String(monthIndex + 1).padStart(2, '0')}_w${weekNum}`;
      const expectedName = `${MONTH_SHORT[monthIndex]} ${year} Week ${weekNum}`;
      return state.weeks.find(w => w.id === expectedId || w.name === expectedName) || null;
    }

    function getWeeksForSelectedMonth(year = calYear, monthIndex = calMonth) {
      const ranges = getMonthWeekRanges(year, monthIndex);
      const matched = [];
      ranges.forEach(r => {
        const rec = findMatchingWeekRecord(year, monthIndex, r.weekNum);
        if (rec) matched.push(rec);
      });
      return matched;
    }

    function syncCalendarToWeek(weekObj) {
      if (!weekObj) return;
      if (weekObj.id && weekObj.id.startsWith('dec_w')) {
        calYear = 2026;
        calMonth = 11;
        return;
      }
      const idMatch = /^wk_(\d{4})_(\d{2})_w\d+$/.exec(weekObj.id || '');
      if (idMatch) {
        calYear = parseInt(idMatch[1], 10);
        calMonth = parseInt(idMatch[2], 10) - 1;
        return;
      }
      if (weekObj.dates && weekObj.dates.includes('-')) {
        const startPart = weekObj.dates.split('-')[0].trim().split(/\s+/);
        if (startPart.length === 3) {
          const mIdx = MONTH_SHORT.findIndex(m => m.toLowerCase() === startPart[1].toLowerCase());
          const yr = parseInt(startPart[2], 10);
          if (mIdx >= 0 && !isNaN(yr)) {
            calMonth = mIdx;
            calYear = yr;
          }
        }
      }
    }

    function createOrSelectPeriod(year, monthIndex, weekNum) {
      calYear = year;
      calMonth = monthIndex;
      const ranges = getMonthWeekRanges(year, monthIndex);
      const targetRange = ranges.find(r => r.weekNum === weekNum) || ranges[0];
      if (!targetRange) return;

      let existing = findMatchingWeekRecord(year, monthIndex, targetRange.weekNum);
      if (!existing) {
        if (!isAdmin()) {
          showToast('View Only mode: cannot initialize a new week', 'info');
          renderAll();
          return;
        }
        const newId = (year === 2026 && monthIndex === 11)
          ? `dec_w${targetRange.weekNum}`
          : `wk_${year}_${String(monthIndex + 1).padStart(2, '0')}_w${targetRange.weekNum}`;
        const newName = (year === 2026 && monthIndex === 11)
          ? `Dec Week ${targetRange.weekNum}`
          : `${MONTH_SHORT[monthIndex]} ${year} Week ${targetRange.weekNum}`;

        const emptyRecords = {};
        state.agents.forEach(a => {
          emptyRecords[a.uid] = { leads: 0, actualTU: 0, actualOthers: 0 };
        });

        existing = {
          id: newId,
          name: newName,
          dates: targetRange.label,
          records: emptyRecords
        };
        state.weeks.push(existing);
        saveState();
        showToast(`Created ${newName} (${targetRange.label})`);
      }

      state.activeTab = existing.id;
      saveState();
      renderAll();
    }

    function onCalendarFilterChange() {
      const ySelect = document.getElementById('cal-year-select');
      const mSelect = document.getElementById('cal-month-select');
      if (!ySelect || !mSelect) return;
      calYear = parseInt(ySelect.value, 10) || 2026;
      calMonth = parseInt(mSelect.value, 10);
      if (isNaN(calMonth)) calMonth = 11;

      const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
      if (state.activeTab !== 'monthly_summary' && monthWeeks.length > 0) {
        state.activeTab = monthWeeks[0].id;
        saveState();
      }
      renderAll();
    }

    function stepCalendarMonth(delta) {
      let nextMonth = calMonth + delta;
      let nextYear = calYear;
      if (nextMonth < 0) {
        nextMonth = 11;
        nextYear--;
      } else if (nextMonth > 11) {
        nextMonth = 0;
        nextYear++;
      }
      calYear = nextYear;
      calMonth = nextMonth;

      const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
      if (state.activeTab !== 'monthly_summary' && monthWeeks.length > 0) {
        state.activeTab = monthWeeks[0].id;
        saveState();
      }
      renderAll();
    }

    function jumpToCurrentDatePeriod() {
      calYear = 2026;
      calMonth = 11;
      const decW1 = state.weeks.find(w => w.id === 'dec_w1') || getWeeksForSelectedMonth(2026, 11)[0];
      if (decW1) {
        state.activeTab = decW1.id;
        saveState();
      }
      renderAll();
    }

    function toggleCalendarPanel() {
      state.calendarCollapsed = !state.calendarCollapsed;
      const body = document.getElementById('calendar-panel-body');
      const chevron = document.getElementById('calendar-chevron');
      if (body) body.classList.toggle('hidden', state.calendarCollapsed);
      if (chevron) {
        chevron.classList.toggle('fa-chevron-down', !state.calendarCollapsed);
        chevron.classList.toggle('fa-chevron-right', state.calendarCollapsed);
      }
    }

    function renderCalendarSection() {
      const ySelect = document.getElementById('cal-year-select');
      const mSelect = document.getElementById('cal-month-select');
      const heading = document.getElementById('mini-cal-heading');
      if (ySelect) {
        if (![...ySelect.options].some(o => Number(o.value) === calYear)) {
          const opt = document.createElement('option');
          opt.value = String(calYear);
          opt.textContent = String(calYear);
          ySelect.appendChild(opt);
        }
        ySelect.value = String(calYear);
      }
      if (mSelect) mSelect.value = String(calMonth);
      if (heading) heading.textContent = `${MONTH_NAMES[calMonth]} ${calYear}`;

      const ranges = getMonthWeekRanges(calYear, calMonth);
      const activeWeekObj = state.weeks.find(w => w.id === state.activeTab) || null;

      // Render week pills
      const pillsContainer = document.getElementById('cal-week-pills');
      if (pillsContainer) {
        let pillsHtml = '';
        ranges.forEach(r => {
          const matched = findMatchingWeekRecord(calYear, calMonth, r.weekNum);
          const isSelected = matched && state.activeTab === matched.id;
          const shortRange = `${String(r.start.getDate()).padStart(2, '0')} ${MONTH_SHORT[r.start.getMonth()]} - ${String(r.end.getDate()).padStart(2, '0')} ${MONTH_SHORT[r.end.getMonth()]}`;
          pillsHtml += `
            <button
              type="button"
              onclick="createOrSelectPeriod(${calYear}, ${calMonth}, ${r.weekNum})"
              class="p-2 rounded-xl border text-left transition cursor-pointer ${
                isSelected
                  ? 'bg-amber-400 border-amber-500 text-slate-950 shadow-xs'
                  : matched
                    ? 'bg-white border-slate-200 hover:border-sky-400 text-slate-800'
                    : 'bg-slate-50 border-dashed border-slate-300 hover:border-amber-400 text-slate-500'
              }"
            >
              <div class="flex items-center justify-between text-xs font-bold">
                <span>Week ${r.weekNum}</span>
                ${matched ? '<span class="w-2 h-2 rounded-full bg-emerald-500"></span>' : '<span class="text-[10px] font-medium opacity-75">+ Init</span>'}
              </div>
              <div class="text-[10px] mt-0.5 truncate opacity-80">${shortRange}</div>
            </button>
          `;
        });

        const isMonthly = state.activeTab === 'monthly_summary';
        pillsHtml += `
          <button
            type="button"
            onclick="switchTab('monthly_summary')"
            class="p-2 rounded-xl border text-left transition cursor-pointer ${
              isMonthly
                ? 'bg-emerald-500 border-emerald-600 text-slate-950 shadow-xs'
                : 'bg-emerald-50/70 border-emerald-200 hover:border-emerald-400 text-emerald-900'
            }"
          >
            <div class="text-xs font-bold flex items-center gap-1">
              <i class="fa-solid fa-chart-pie text-[10px]"></i>
              <span>Summary</span>
            </div>
            <div class="text-[10px] mt-0.5 truncate opacity-80">${MONTH_SHORT[calMonth]} Rollup</div>
          </button>
        `;
        pillsContainer.innerHTML = pillsHtml;
      }

      // Update status box
      const statusBox = document.getElementById('cal-selected-status-box');
      if (statusBox) {
        if (state.activeTab === 'monthly_summary') {
          const monthWeeksCount = getWeeksForSelectedMonth(calYear, calMonth).length;
          statusBox.innerHTML = `
            <div>
              <div class="text-xs font-bold text-slate-900">Viewing ${MONTH_NAMES[calMonth]} ${calYear} Summary</div>
              <div class="text-[11px] text-slate-500">Aggregating ${monthWeeksCount} saved week${monthWeeksCount === 1 ? '' : 's'} in ${MONTH_SHORT[calMonth]} ${calYear}</div>
            </div>
            <span class="text-xs font-semibold text-emerald-700 bg-emerald-100 px-2.5 py-1 rounded-lg">Rollup Active</span>
          `;
        } else if (activeWeekObj) {
          statusBox.innerHTML = `
            <div>
              <div class="text-xs font-bold text-slate-900">${activeWeekObj.name}</div>
              <div class="text-[11px] text-slate-500">${activeWeekObj.dates}</div>
            </div>
            <span class="text-xs font-semibold text-sky-700 bg-sky-100 px-2.5 py-1 rounded-lg">Active Period</span>
          `;
        } else {
          statusBox.innerHTML = `
            <div>
              <div class="text-xs font-bold text-slate-800">${MONTH_NAMES[calMonth]} ${calYear}</div>
              <div class="text-[11px] text-slate-500">Select a week pill or click a day on the calendar to open.</div>
            </div>
            ${isAdmin() ? `<button type="button" onclick="createOrSelectPeriod(${calYear}, ${calMonth}, 1)" class="px-3 py-1.5 rounded-lg bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold cursor-pointer">+ Start Week 1</button>` : ''}
          `;
        }
      }

      // Render Mini Calendar Grid
      const grid = document.getElementById('mini-cal-grid');
      const weekSummary = document.getElementById('mini-cal-week-summary');
      if (grid) {
        const firstDayOfMonth = new Date(calYear, calMonth, 1);
        const startWeekday = firstDayOfMonth.getDay();
        const gridStart = new Date(calYear, calMonth, 1 - startWeekday);

        let activeStart = null;
        let activeEnd = null;
        if (activeWeekObj && activeWeekObj.dates && activeWeekObj.dates.includes('-')) {
          const parts = activeWeekObj.dates.split('-');
          const sParts = parts[0].trim().split(/\s+/);
          if (sParts.length === 3) {
            const sMon = MONTH_SHORT.findIndex(m => m.toLowerCase() === sParts[1].toLowerCase());
            if (sMon >= 0) activeStart = new Date(parseInt(sParts[2], 10), sMon, parseInt(sParts[0], 10));
          }
          activeEnd = parseWeekEndDate(activeWeekObj.dates);
        }

        let cellsHtml = '';
        for (let i = 0; i < 42; i++) {
          const cellDate = new Date(gridStart.getFullYear(), gridStart.getMonth(), gridStart.getDate() + i);
          const inCurrentMonth = cellDate.getMonth() === calMonth;
          const cellTime = cellDate.getTime();

          // Determine which week of the selected month this date falls into
          const matchedRange = ranges.find(r => cellTime >= r.start.getTime() && cellTime <= r.end.getTime());
          const matchedWeek = matchedRange ? findMatchingWeekRecord(calYear, calMonth, matchedRange.weekNum) : null;
          const isInActiveWeek = activeStart && activeEnd && cellTime >= activeStart.getTime() && cellTime <= activeEnd.getTime();

          let cellClasses = 'py-1.5 rounded-lg text-center transition border ';
          if (isInActiveWeek) {
            cellClasses += 'bg-amber-400 border-amber-500 text-slate-950 font-extrabold shadow-2xs ';
          } else if (matchedWeek && inCurrentMonth) {
            cellClasses += 'bg-emerald-50 border-emerald-300 text-emerald-950 font-semibold hover:bg-emerald-100 ';
          } else if (inCurrentMonth) {
            cellClasses += 'bg-white border-slate-200/70 text-slate-700 hover:border-sky-400 ';
          } else {
            cellClasses += 'bg-transparent border-transparent text-slate-300 ';
          }

          const clickAttr = matchedRange
            ? `onclick="createOrSelectPeriod(${calYear}, ${calMonth}, ${matchedRange.weekNum})"`
            : '';
          const cursorClass = matchedRange ? 'cursor-pointer' : 'cursor-default';

          cellsHtml += `
            <button type="button" ${clickAttr} class="${cellClasses} ${cursorClass}">
              ${cellDate.getDate()}
            </button>
          `;
        }
        grid.innerHTML = cellsHtml;
      }

      if (weekSummary) {
        const savedCount = getWeeksForSelectedMonth(calYear, calMonth).length;
        weekSummary.textContent = `${savedCount} of ${ranges.length} weeks initialized`;
      }
    }

    // =========================================================================
    // 3. STATE PERSISTENCE (LocalStorage)
    // =========================================================================
    function loadState() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (parsed && parsed.rules && parsed.agents && parsed.weeks) {
            state = parsed;
          }
        }
      } catch (err) {
        console.error('Failed to load saved tracker state:', err);
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        const badge = document.getElementById('autosave-badge');
        if (badge) {
          badge.innerHTML = '<i class="fa-solid fa-cloud-check"></i> Saved locally';
        }
      } catch (err) {
        console.error('Failed to save state:', err);
      }
    }

    // =========================================================================
    // 4. RENDERING FUNCTIONS
    // =========================================================================
    function renderAll() {
      applyRoleUIState();
      renderCalendarSection();
      renderWeekTabs();
      renderRulesSummary();

      const isMonthly = state.activeTab === 'monthly_summary';
      document.getElementById('weekly-view').classList.toggle('hidden', isMonthly);
      document.getElementById('monthly-view').classList.toggle('hidden', !isMonthly);
      document.getElementById('week-toolbar').classList.toggle('hidden', isMonthly || !isAdmin());

      if (isMonthly) {
        renderMonthlySummary();
      } else {
        renderWeeklyView();
      }
    }

    function renderWeekTabs() {
      const container = document.getElementById('week-tabs');
      const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
      let html = `
        <span class="px-2.5 py-1 rounded-lg bg-slate-800/90 text-slate-300 text-[11px] font-bold uppercase tracking-wider border border-slate-700/80 mr-1">
          ${MONTH_SHORT[calMonth]} ${calYear}
        </span>
      `;

      if (monthWeeks.length === 0) {
        html += `
          <span class="text-xs text-slate-400 px-2 py-1">No weeks created yet for ${MONTH_SHORT[calMonth]} ${calYear}</span>
        `;
      } else {
        monthWeeks.forEach(week => {
          const isActive = state.activeTab === week.id;
          html += `
            <button
              onclick="switchTab('${week.id}')"
              class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-2 cursor-pointer ${
                isActive
                  ? 'bg-amber-400 text-slate-950 shadow-sm'
                  : 'text-slate-300 hover:bg-slate-800 hover:text-white'
              }"
            >
              <span>${week.name}</span>
            </button>
          `;
        });
      }

      const isMonthly = state.activeTab === 'monthly_summary';
      html += `
        <div class="h-4 w-px bg-slate-700 mx-1"></div>
        <button
          onclick="switchTab('monthly_summary')"
          class="px-3.5 py-1.5 rounded-xl text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 cursor-pointer ${
            isMonthly
              ? 'bg-emerald-500 text-slate-950 shadow-sm'
              : 'text-emerald-300 hover:bg-slate-800 hover:text-emerald-200'
          }"
        >
          <i class="fa-solid fa-chart-pie text-xs"></i>
          <span>${MONTH_SHORT[calMonth]} Summary</span>
        </button>
      `;

      container.innerHTML = html;
    }

    function renderRulesSummary() {
      const r = state.rules;
      const totalPct = Number((r.tuPercent + r.othersPercent).toFixed(2));

      document.getElementById('th-tu-pct').textContent = `(${r.tuPercent}%)`;
      document.getElementById('th-others-pct').textContent = `(${r.othersPercent}%)`;
      document.getElementById('th-total-pct').textContent = `(${totalPct}%)`;

      document.getElementById('active-rule-caption').innerHTML = `
        Target: <strong class="text-slate-700">${r.tuPercent}% TU</strong> + <strong class="text-slate-700">${r.othersPercent}% Others</strong> (${totalPct}% Total)
        &bull; TU Deficit covered at <strong class="text-slate-700">${r.substitutionRatio}x</strong> excess Others
        &bull; Base Bonus: <strong class="text-slate-700">${fmtMoney(r.baseBonus)} BDT</strong> (+${r.extraTuRate}/TU, +${r.extraOthersRate}/Others)
      `;

      document.getElementById('rules-summary-list').innerHTML = `
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-emerald-500 mt-0.5"></i>
          <span><strong>Minimum Targets:</strong> ${r.tuPercent}% TransUnion &amp; ${r.othersPercent}% Others of assigned leads (${totalPct}% combined).</span>
        </li>
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-emerald-500 mt-0.5"></i>
          <span><strong>Base Bonus:</strong> <strong>${fmtMoney(r.baseBonus)} BDT</strong> awarded once combined targets are achieved.</span>
        </li>
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-emerald-500 mt-0.5"></i>
          <span><strong>Extra Sales Commission:</strong> <strong>+${r.extraTuRate} BDT</strong> per extra TU sale &amp; <strong>+${r.extraOthersRate} BDT</strong> per net extra Others sale.</span>
        </li>
        <li class="flex items-start gap-2">
          <i class="fa-solid fa-circle-check text-amber-500 mt-0.5"></i>
          <span><strong>Deficit Substitution:</strong> 1 missing TU sale can be offset by <strong>${r.substitutionRatio}</strong> extra Others sales (after meeting Others target).</span>
        </li>
      `;
    }

    function renderWeeklyView() {
      const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
      const week = monthWeeks.find(w => w.id === state.activeTab)
        || state.weeks.find(w => w.id === state.activeTab)
        || monthWeeks[0];

      if (!week) {
        const ranges = getMonthWeekRanges(calYear, calMonth);
        const firstRange = ranges[0];
        document.getElementById('active-period-title').textContent = `${MONTH_NAMES[calMonth]} ${calYear} — No Active Week`;
        document.getElementById('active-period-dates').innerHTML = `<i class="fa-regular fa-calendar text-slate-400"></i><span>${firstRange ? firstRange.label : ''}</span>`;
        document.getElementById('sales-table-body').innerHTML = `
          <tr>
            <td colspan="14" class="py-10 px-4 text-center text-sm text-slate-500">
              No weekly sheet has been initialized for <strong>${MONTH_NAMES[calMonth]} ${calYear}</strong> yet.
              ${isAdmin() ? `<button onclick="createOrSelectPeriod(${calYear}, ${calMonth}, 1)" class="ml-2 inline-flex items-center gap-1 px-3 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-slate-950 text-xs font-bold cursor-pointer">+ Create ${MONTH_SHORT[calMonth]} Week 1</button>` : ''}
            </td>
          </tr>
        `;
        document.getElementById('sales-table-foot').innerHTML = '';
        updateKPICards({
          leads: 0, agentCount: state.agents.length, actualSales: 0, targetSales: 0,
          actualTU: 0, targetTU: 0, actualOthers: 0, targetOthers: 0,
          achievedCount: 0, totalPeriods: state.agents.length, achievedLabel: `/ ${state.agents.length} employees`,
          baseBonus: 0, extraBonus: 0, totalBonus: 0
        });
        renderWeeklyChart([], [], [], []);
        return;
      }

      document.getElementById('active-period-title').textContent = week.name;
      document.getElementById('active-period-dates').innerHTML = `<i class="fa-regular fa-calendar text-slate-400"></i><span>${week.dates}</span>`;

      const tbody = document.getElementById('sales-table-body');
      let rowsHtml = '';

      let sumLeads = 0;
      let sumTargetTU = 0;
      let sumTargetOthers = 0;
      let sumTotalTarget = 0;
      let sumActualTU = 0;
      let sumActualOthers = 0;
      let sumTotalActual = 0;
      let achievedCount = 0;
      let sumExtraTU = 0;
      let sumExtraOthers = 0;
      let sumBaseBonus = 0;
      let sumExtraBonus = 0;
      let sumTotalBonus = 0;

      const chartLabels = [];
      const chartTargetData = [];
      const chartActualTUData = [];
      const chartActualOthersData = [];

      const editable = isAdmin();

      state.agents.forEach(agent => {
        if (!week.records[agent.uid]) {
          week.records[agent.uid] = { leads: 0, actualTU: 0, actualOthers: 0 };
        }
        const rec = week.records[agent.uid];
        const m = calculateAgentMetrics(rec, state.rules);

        sumLeads += m.leads;
        sumTargetTU += m.targetTU;
        sumTargetOthers += m.targetOthers;
        sumTotalTarget += m.totalTarget;
        sumActualTU += m.actualTU;
        sumActualOthers += m.actualOthers;
        sumTotalActual += m.totalActual;
        if (m.achieved) achievedCount++;
        sumExtraTU += m.extraTU;
        sumExtraOthers += m.extraOthers;
        sumBaseBonus += m.baseBonus;
        sumExtraBonus += m.extraBonus;
        sumTotalBonus += m.totalBonus;

        chartLabels.push(`${agent.name.split(' ')[0]} (${agent.empId})`);
        chartTargetData.push(Number(m.totalTarget.toFixed(2)));
        chartActualTUData.push(m.actualTU);
        chartActualOthersData.push(m.actualOthers);

        const statusBadge = m.achieved
          ? `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-bold bg-emerald-100 text-emerald-800 border border-emerald-200"><i class="fa-solid fa-check text-[10px]"></i> Achieved</span>`
          : `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200">Not Achieved</span>`;

        const insightColor =
          m.insightType === 'success' ? 'text-emerald-600' :
          m.insightType === 'sub' ? 'text-amber-600 font-medium' :
          m.insightType === 'miss' ? 'text-rose-500' : 'text-slate-400';

        const inputAttr = editable
          ? ''
          : 'disabled title="View Only Mode"';
        const inputStyle = editable
          ? 'bg-white border-slate-300 text-slate-900 focus:outline-none focus:ring-2 focus:ring-amber-500'
          : 'bg-slate-100 border-slate-200 text-slate-600 cursor-not-allowed';

        rowsHtml += `
          <tr class="hover:bg-slate-50/90 transition">
            <td class="py-3 px-4 sticky left-0 bg-white z-10 border-r border-slate-100">
              <div class="font-semibold text-slate-900">${agent.name}</div>
              <div class="text-[11px] text-slate-400">ID: ${agent.empId}</div>
            </td>
            <td class="py-2.5 px-3 text-center bg-indigo-50/25">
              <input
                type="number"
                min="0"
                step="1"
                value="${rec.leads}"
                ${inputAttr}
                onchange="updateCell('${week.id}', '${agent.uid}', 'leads', this.value)"
                class="w-20 text-center font-semibold rounded-lg border px-2 py-1.5 text-sm ${inputStyle}"
              />
            </td>
            <td class="py-3 px-3 text-right text-slate-600 font-medium">${fmt(m.targetTU, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-600 font-medium">${fmt(m.targetOthers, 1)}</td>
            <td class="py-3 px-3 text-right font-bold text-slate-800">${fmt(m.totalTarget, 1)}</td>
            <td class="py-2.5 px-3 text-center bg-sky-50/25">
              <input
                type="number"
                min="0"
                step="1"
                value="${rec.actualTU}"
                ${inputAttr}
                onchange="updateCell('${week.id}', '${agent.uid}', 'actualTU', this.value)"
                class="w-20 text-center font-semibold rounded-lg border px-2 py-1.5 text-sm ${inputStyle}"
              />
            </td>
            <td class="py-2.5 px-3 text-center bg-sky-50/25">
              <input
                type="number"
                min="0"
                step="1"
                value="${rec.actualOthers}"
                ${inputAttr}
                onchange="updateCell('${week.id}', '${agent.uid}', 'actualOthers', this.value)"
                class="w-20 text-center font-semibold rounded-lg border px-2 py-1.5 text-sm ${inputStyle}"
              />
            </td>
            <td class="py-3 px-3 text-right font-bold text-slate-900">${fmt(m.totalActual, 1)}</td>
            <td class="py-2.5 px-3 text-center">
              <div>${statusBadge}</div>
              <div class="text-[10px] mt-1 ${insightColor} leading-tight">${m.insight}</div>
            </td>
            <td class="py-3 px-3 text-right text-slate-600">${fmt(m.extraTU, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-600">${fmt(m.extraOthers, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-700 font-medium">${fmtMoney(m.baseBonus)}</td>
            <td class="py-3 px-3 text-right text-slate-700 font-medium">${fmtMoney(m.extraBonus)}</td>
            <td class="py-3 px-4 text-right font-extrabold ${m.totalBonus > 0 ? 'text-emerald-700 bg-amber-50/50' : 'text-slate-400'}">
              ${fmtMoney(m.totalBonus)}
            </td>
          </tr>
        `;
      });

      tbody.innerHTML = rowsHtml;

      document.getElementById('sales-table-foot').innerHTML = `
        <tr>
          <td class="py-3.5 px-4 sticky left-0 bg-slate-900 z-10">Total / Summary</td>
          <td class="py-3.5 px-3 text-center">${fmtMoney(sumLeads)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumTargetTU, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumTargetOthers, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumTotalTarget, 1)}</td>
          <td class="py-3.5 px-3 text-center">${fmt(sumActualTU, 1)}</td>
          <td class="py-3.5 px-3 text-center">${fmt(sumActualOthers, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumTotalActual, 1)}</td>
          <td class="py-3.5 px-3 text-center text-amber-300">${achievedCount} / ${state.agents.length} Achieved</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumExtraTU, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(sumExtraOthers, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmtMoney(sumBaseBonus)}</td>
          <td class="py-3.5 px-3 text-right">${fmtMoney(sumExtraBonus)}</td>
          <td class="py-3.5 px-4 text-right text-amber-400 text-sm">${fmtMoney(sumTotalBonus)} BDT</td>
        </tr>
      `;

      updateKPICards({
        leads: sumLeads,
        agentCount: state.agents.length,
        actualSales: sumTotalActual,
        targetSales: sumTotalTarget,
        actualTU: sumActualTU,
        targetTU: sumTargetTU,
        actualOthers: sumActualOthers,
        targetOthers: sumTargetOthers,
        achievedCount,
        totalPeriods: state.agents.length,
        achievedLabel: `/ ${state.agents.length} employees`,
        baseBonus: sumBaseBonus,
        extraBonus: sumExtraBonus,
        totalBonus: sumTotalBonus
      });

      renderWeeklyChart(chartLabels, chartTargetData, chartActualTUData, chartActualOthersData);
    }

    function renderMonthlySummary() {
      const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
      const ranges = getMonthWeekRanges(calYear, calMonth);
      const firstDates = (monthWeeks[0]?.dates || ranges[0]?.label || '').split('-')[0]?.trim() || '';
      const lastDates = (monthWeeks[monthWeeks.length - 1]?.dates || ranges[ranges.length - 1]?.label || '').split('-')[1]?.trim() || '';
      document.getElementById('active-period-title').textContent = `${MONTH_NAMES[calMonth]} ${calYear} Summary (${monthWeeks.length} Weeks)`;
      document.getElementById('active-period-dates').innerHTML = `<i class="fa-regular fa-calendar text-slate-400"></i><span>${firstDates} - ${lastDates}</span>`;

      const agentTotals = {};
      state.agents.forEach(a => {
        agentTotals[a.uid] = {
          agent: a,
          leads: 0,
          targetTU: 0,
          targetOthers: 0,
          totalTarget: 0,
          actualTU: 0,
          actualOthers: 0,
          totalActual: 0,
          weeksAchieved: 0,
          baseBonus: 0,
          extraBonus: 0,
          totalBonus: 0
        };
      });

      let grandLeads = 0;
      let grandTargetTU = 0;
      let grandTargetOthers = 0;
      let grandTotalTarget = 0;
      let grandActualTU = 0;
      let grandActualOthers = 0;
      let grandTotalActual = 0;
      let grandAchievedSlots = 0;
      let grandBaseBonus = 0;
      let grandExtraBonus = 0;
      let grandTotalBonus = 0;

      let weeksTableHtml = '';

      monthWeeks.forEach(week => {
        let wLeads = 0, wTarget = 0, wActTU = 0, wActOthers = 0, wAchieved = 0, wBonus = 0;

        state.agents.forEach(agent => {
          const rec = week.records[agent.uid] || { leads: 0, actualTU: 0, actualOthers: 0 };
          const m = calculateAgentMetrics(rec, state.rules);

          const agg = agentTotals[agent.uid];
          agg.leads += m.leads;
          agg.targetTU += m.targetTU;
          agg.targetOthers += m.targetOthers;
          agg.totalTarget += m.totalTarget;
          agg.actualTU += m.actualTU;
          agg.actualOthers += m.actualOthers;
          agg.totalActual += m.totalActual;
          if (m.achieved) agg.weeksAchieved++;
          agg.baseBonus += m.baseBonus;
          agg.extraBonus += m.extraBonus;
          agg.totalBonus += m.totalBonus;

          wLeads += m.leads;
          wTarget += m.totalTarget;
          wActTU += m.actualTU;
          wActOthers += m.actualOthers;
          if (m.achieved) wAchieved++;
          wBonus += m.totalBonus;

          grandLeads += m.leads;
          grandTargetTU += m.targetTU;
          grandTargetOthers += m.targetOthers;
          grandTotalTarget += m.totalTarget;
          grandActualTU += m.actualTU;
          grandActualOthers += m.actualOthers;
          grandTotalActual += m.totalActual;
          if (m.achieved) grandAchievedSlots++;
          grandBaseBonus += m.baseBonus;
          grandExtraBonus += m.extraBonus;
          grandTotalBonus += m.totalBonus;
        });

        weeksTableHtml += `
          <tr onclick="switchTab('${week.id}')" class="hover:bg-amber-50/60 cursor-pointer transition">
            <td class="py-3 px-4">
              <div class="font-semibold text-slate-900">${week.name}</div>
              <div class="text-[11px] text-slate-400">${week.dates}</div>
            </td>
            <td class="py-3 px-3 text-right font-medium text-slate-700">${fmtMoney(wLeads)}</td>
            <td class="py-3 px-3 text-right text-slate-600">${fmt(wTarget, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-700">${fmt(wActTU, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-700">${fmt(wActOthers, 1)}</td>
            <td class="py-3 px-3 text-center">
              <span class="px-2 py-0.5 rounded-full text-xs font-semibold ${wAchieved > 0 ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-500'}">
                ${wAchieved} / ${state.agents.length}
              </span>
            </td>
            <td class="py-3 px-4 text-right font-bold text-slate-900">${fmtMoney(wBonus)} BDT</td>
          </tr>
        `;
      });

      if (monthWeeks.length === 0) {
        weeksTableHtml = `
          <tr>
            <td colspan="7" class="py-8 px-4 text-center text-xs text-slate-500">
              No weeks recorded yet for ${MONTH_NAMES[calMonth]} ${calYear}.
            </td>
          </tr>
        `;
      }

      document.getElementById('monthly-weeks-body').innerHTML = weeksTableHtml;

      let agentRowsHtml = '';
      const chartNames = [];
      const chartBonuses = [];

      state.agents.forEach(agent => {
        const agg = agentTotals[agent.uid];
        chartNames.push(`${agent.name.split(' ')[0]} (${agent.empId})`);
        chartBonuses.push(Math.round(agg.totalBonus));

        agentRowsHtml += `
          <tr class="hover:bg-slate-50 transition">
            <td class="py-3 px-4 sticky left-0 bg-white z-10 border-r border-slate-100">
              <div class="font-semibold text-slate-900">${agent.name}</div>
              <div class="text-[11px] text-slate-400">ID: ${agent.empId}</div>
            </td>
            <td class="py-3 px-3 text-right font-medium">${fmtMoney(agg.leads)}</td>
            <td class="py-3 px-3 text-right text-slate-600">${fmt(agg.targetTU, 1)}</td>
            <td class="py-3 px-3 text-right text-slate-600">${fmt(agg.targetOthers, 1)}</td>
            <td class="py-3 px-3 text-right font-semibold text-slate-800">${fmt(agg.totalTarget, 1)}</td>
            <td class="py-3 px-3 text-right bg-sky-50/25 font-medium text-sky-900">${fmt(agg.actualTU, 1)}</td>
            <td class="py-3 px-3 text-right bg-sky-50/25 font-medium text-sky-900">${fmt(agg.actualOthers, 1)}</td>
            <td class="py-3 px-3 text-right font-bold text-slate-900">${fmt(agg.totalActual, 1)}</td>
            <td class="py-3 px-3 text-center">
              <span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${agg.weeksAchieved > 0 ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-100 text-slate-500'}">
                ${agg.weeksAchieved} / ${monthWeeks.length} wks
              </span>
            </td>
            <td class="py-3 px-3 text-right text-slate-700">${fmtMoney(agg.baseBonus)}</td>
            <td class="py-3 px-3 text-right text-slate-700">${fmtMoney(agg.extraBonus)}</td>
            <td class="py-3 px-4 text-right font-extrabold ${agg.totalBonus > 0 ? 'text-emerald-700 bg-amber-50/50' : 'text-slate-400'}">
              ${fmtMoney(agg.totalBonus)}
            </td>
          </tr>
        `;
      });

      document.getElementById('monthly-agent-body').innerHTML = agentRowsHtml;

      const totalSlots = state.agents.length * monthWeeks.length;
      document.getElementById('monthly-agent-foot').innerHTML = `
        <tr>
          <td class="py-3.5 px-4 sticky left-0 bg-slate-900 z-10">Total / Summary</td>
          <td class="py-3.5 px-3 text-right">${fmtMoney(grandLeads)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandTargetTU, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandTargetOthers, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandTotalTarget, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandActualTU, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandActualOthers, 1)}</td>
          <td class="py-3.5 px-3 text-right">${fmt(grandTotalActual, 1)}</td>
          <td class="py-3.5 px-3 text-center text-amber-300">${grandAchievedSlots} / ${totalSlots}</td>
          <td class="py-3.5 px-3 text-right">${fmtMoney(grandBaseBonus)}</td>
          <td class="py-3.5 px-3 text-right">${fmtMoney(grandExtraBonus)}</td>
          <td class="py-3.5 px-4 text-right text-amber-400 text-sm">${fmtMoney(grandTotalBonus)} BDT</td>
        </tr>
      `;

      updateKPICards({
        leads: grandLeads,
        agentCount: state.agents.length,
        actualSales: grandTotalActual,
        targetSales: grandTotalTarget,
        actualTU: grandActualTU,
        targetTU: grandTargetTU,
        actualOthers: grandActualOthers,
        targetOthers: grandTargetOthers,
        achievedCount: grandAchievedSlots,
        totalPeriods: totalSlots,
        achievedLabel: `/ ${totalSlots} agent-wks`,
        baseBonus: grandBaseBonus,
        extraBonus: grandExtraBonus,
        totalBonus: grandTotalBonus
      });

      renderMonthlyBonusChart(chartNames, chartBonuses);
    }

    function updateKPICards(data) {
      document.getElementById('kpi-leads').textContent = fmtMoney(data.leads);
      const avgLeads = data.agentCount > 0 ? (data.leads / data.agentCount) : 0;
      document.getElementById('kpi-avg-leads').textContent = fmt(avgLeads, 1);

      document.getElementById('kpi-actual-sales').textContent = fmt(data.actualSales, 1);
      document.getElementById('kpi-target-sales').textContent = fmt(data.targetSales, 1);
      const pct = data.targetSales > 0 ? Math.min(100, (data.actualSales / data.targetSales) * 100) : 0;
      document.getElementById('kpi-sales-bar').style.width = `${pct}%`;
      document.getElementById('kpi-tu-breakdown').textContent = `TU: ${fmt(data.actualTU, 1)} / ${fmt(data.targetTU, 1)}`;
      document.getElementById('kpi-others-breakdown').textContent = `Others: ${fmt(data.actualOthers, 1)} / ${fmt(data.targetOthers, 1)}`;

      document.getElementById('kpi-achieved-count').textContent = data.achievedCount;
      document.getElementById('kpi-achieved-total').textContent = data.achievedLabel;
      const qualRate = data.totalPeriods > 0 ? ((data.achievedCount / data.totalPeriods) * 100) : 0;
      document.getElementById('kpi-achieved-rate').textContent = `${fmt(qualRate, 1)}%`;

      document.getElementById('kpi-total-bonus').textContent = fmtMoney(data.totalBonus);
      document.getElementById('kpi-base-bonus-split').textContent = `Base: ${fmtMoney(data.baseBonus)} BDT`;
      document.getElementById('kpi-extra-bonus-split').textContent = `Extra: ${fmtMoney(data.extraBonus)} BDT`;
    }

    // =========================================================================
    // 5. CHARTS (Chart.js)
    // =========================================================================
    function renderWeeklyChart(labels, targetData, tuData, othersData) {
      const ctx = document.getElementById('salesChart').getContext('2d');
      if (salesChartInstance) salesChartInstance.destroy();

      salesChartInstance = new Chart(ctx, {
        type: 'bar',
        data: {
          labels,
          datasets: [
            {
              label: 'Total Target Sales',
              data: targetData,
              backgroundColor: '#94a3b8',
              borderRadius: 6
            },
            {
              label: 'Actual TransUnion (TU)',
              data: tuData,
              backgroundColor: '#0284c7',
              borderRadius: 6,
              stack: 'actual'
            },
            {
              label: 'Actual Others',
              data: othersData,
              backgroundColor: '#f59e0b',
              borderRadius: 6,
              stack: 'actual'
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { boxWidth: 12, font: { family: 'Inter', size: 11 } }
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              grid: { color: '#f1f5f9' },
              ticks: { font: { family: 'Inter', size: 11 } }
            },
            x: {
              grid: { display: false },
              ticks: { font: { family: 'Inter', size: 11 } }
            }
          }
        }
      });
    }

    function renderMonthlyBonusChart(labels, bonuses) {
      const ctx = document.getElementById('monthlyBonusChart').getContext('2d');
      if (monthlyBonusChartInstance) monthlyBonusChartInstance.destroy();

      monthlyBonusChartInstance = new Chart(ctx, {
        type: 'doughnut',
        data: {
          labels,
          datasets: [{
            data: bonuses.some(b => b > 0) ? bonuses : [1],
            backgroundColor: bonuses.some(b => b > 0)
              ? ['#f59e0b', '#0284c7', '#10b981', '#6366f1', '#ec4899', '#8b5cf6']
              : ['#e2e8f0'],
            borderWidth: 2,
            borderColor: '#ffffff'
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { boxWidth: 12, font: { family: 'Inter', size: 11 } }
            },
            tooltip: {
              callbacks: {
                label: (ctx) => bonuses.some(b => b > 0)
                  ? ` ${ctx.label}: ${fmtMoney(ctx.raw)} BDT`
                  : ' No bonuses earned yet'
              }
            }
          }
        }
      });
    }

    // =========================================================================
    // 6. USER ACTIONS & CRUD HANDLERS
    // =========================================================================
    function switchTab(tabId) {
      state.activeTab = tabId;
      if (tabId !== 'monthly_summary') {
        const wk = state.weeks.find(w => w.id === tabId);
        if (wk) syncCalendarToWeek(wk);
      }
      saveState();
      renderAll();
    }

    function updateCell(weekId, agentUid, field, rawValue) {
      if (!isAdmin()) {
        showToast('View Only mode: editing is disabled', 'info');
        renderAll();
        return;
      }
      const week = state.weeks.find(w => w.id === weekId);
      if (!week) return;
      if (!week.records[agentUid]) {
        week.records[agentUid] = { leads: 0, actualTU: 0, actualOthers: 0 };
      }
      const val = Math.max(0, parseFloat(rawValue) || 0);
      week.records[agentUid][field] = val;
      saveState();
      renderAll();
    }

    function clearCurrentWeekData() {
      if (!isAdmin()) return;
      const week = state.weeks.find(w => w.id === state.activeTab);
      if (!week) return;
      state.agents.forEach(a => {
        week.records[a.uid] = { leads: 0, actualTU: 0, actualOthers: 0 };
      });
      saveState();
      renderAll();
      showToast(`Cleared all entries for ${week.name}`, 'info');
    }

    function addNewWeekCycle() {
      if (!isAdmin()) {
        showToast('Switch to Admin Mode to add a new week', 'info');
        return;
      }
      const ranges = getMonthWeekRanges(calYear, calMonth);
      const existingInMonth = getWeeksForSelectedMonth(calYear, calMonth);
      if (existingInMonth.length < ranges.length) {
        const nextMissingRange = ranges.find(r => !findMatchingWeekRecord(calYear, calMonth, r.weekNum));
        if (nextMissingRange) {
          createOrSelectPeriod(calYear, calMonth, nextMissingRange.weekNum);
          return;
        }
      }

      const nextWeekNum = existingInMonth.length + 1;
      const newId = `wk_${calYear}_${String(calMonth + 1).padStart(2, '0')}_w${nextWeekNum}`;
      const emptyRecords = {};
      state.agents.forEach(a => {
        emptyRecords[a.uid] = { leads: 0, actualTU: 0, actualOthers: 0 };
      });

      let nextLabel = 'Custom Date Range';
      const lastWeekInMonth = existingInMonth[existingInMonth.length - 1];
      const lastEndDate = lastWeekInMonth ? parseWeekEndDate(lastWeekInMonth.dates) : null;
      if (lastEndDate) {
        const nextStart = new Date(lastEndDate.getFullYear(), lastEndDate.getMonth(), lastEndDate.getDate() + 1);
        const nextEnd = new Date(nextStart.getFullYear(), nextStart.getMonth(), nextStart.getDate() + 6);
        nextLabel = `${formatShortDate(nextStart)} - ${formatShortDate(nextEnd)}`;
      }
      const nextName = `${MONTH_SHORT[calMonth]} W${nextWeekNum} (${calYear})`;

      state.weeks.push({
        id: newId,
        name: nextName,
        dates: nextLabel,
        records: emptyRecords
      });
      state.activeTab = newId;
      saveState();
      renderAll();
      showToast(`Added ${nextName} (${nextLabel})`);
    }

    // Modals Helpers
    function openModal(id) {
      const el = document.getElementById(id);
      el.classList.remove('hidden');
      el.classList.add('flex');
    }

    function closeModal(id) {
      const el = document.getElementById(id);
      el.classList.add('hidden');
      el.classList.remove('flex');
    }

    // Share & Access Links Modal
    function openShareModal() {
      populateAccessLinks();
      openModal('share-modal');
    }

    function populateAccessLinks() {
      const includePeriod = document.getElementById('include-period-in-link')?.checked;
      const baseUrl = new URL(window.location.href);
      baseUrl.searchParams.delete('role');
      baseUrl.searchParams.delete('period');

      const adminUrl = new URL(baseUrl.toString());
      adminUrl.searchParams.set('role', 'admin');
      if (includePeriod) adminUrl.searchParams.set('period', state.activeTab);

      const viewUrl = new URL(baseUrl.toString());
      viewUrl.searchParams.set('role', 'view');
      if (includePeriod) viewUrl.searchParams.set('period', state.activeTab);

      const adminInput = document.getElementById('admin-url-input');
      const viewInput = document.getElementById('view-only-url-input');
      if (adminInput) adminInput.value = adminUrl.toString();
      if (viewInput) viewInput.value = viewUrl.toString();

      const adminBtn = document.getElementById('switch-to-admin-btn');
      const viewBtn = document.getElementById('switch-to-view-btn');
      const desc = document.getElementById('modal-current-role-desc');
      if (adminBtn && viewBtn && desc) {
        if (isAdmin()) {
          adminBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer bg-amber-500 text-slate-950 shadow-2xs';
          viewBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer text-slate-600 hover:text-slate-900';
          desc.innerHTML = 'You are currently in <strong>Admin Mode</strong> (full editing &amp; management enabled).';
        } else {
          adminBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer text-slate-600 hover:text-slate-900';
          viewBtn.className = 'px-3 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer bg-sky-600 text-white shadow-2xs';
          desc.innerHTML = 'You are currently in <strong>View Only Mode</strong> (read-only access active).';
        }
      }
    }

    function copyAccessLink(roleType) {
      const input = document.getElementById(roleType === 'admin' ? 'admin-url-input' : 'view-only-url-input');
      if (!input) return;
      input.select();
      input.setSelectionRange(0, 99999);
      try {
        document.execCommand('copy');
        showToast(roleType === 'admin' ? 'Admin Link copied to clipboard!' : 'View Only Link copied to clipboard!');
      } catch (err) {
        showToast('Could not copy automatically — please copy from the box', 'info');
      }
    }

    // Rules Modal
    function openRulesModal() {
      if (!isAdmin()) return;
      document.getElementById('rule-tu-pct').value = state.rules.tuPercent;
      document.getElementById('rule-others-pct').value = state.rules.othersPercent;
      document.getElementById('rule-sub-ratio').value = state.rules.substitutionRatio;
      document.getElementById('rule-base-bonus').value = state.rules.baseBonus;
      document.getElementById('rule-extra-tu').value = state.rules.extraTuRate;
      document.getElementById('rule-extra-others').value = state.rules.extraOthersRate;
      openModal('rules-modal');
    }

    function saveRules(e) {
      e.preventDefault();
      if (!isAdmin()) return;
      state.rules = {
        tuPercent: parseFloat(document.getElementById('rule-tu-pct').value) || 0,
        othersPercent: parseFloat(document.getElementById('rule-others-pct').value) || 0,
        substitutionRatio: Math.max(0.1, parseFloat(document.getElementById('rule-sub-ratio').value) || 1.5),
        baseBonus: parseFloat(document.getElementById('rule-base-bonus').value) || 0,
        extraTuRate: parseFloat(document.getElementById('rule-extra-tu').value) || 0,
        extraOthersRate: parseFloat(document.getElementById('rule-extra-others').value) || 0
      };
      saveState();
      closeModal('rules-modal');
      renderAll();
      showToast('Rules updated & all bonuses recalculated');
    }

    function restoreDefaultRules() {
      if (!isAdmin()) return;
      state.rules = JSON.parse(JSON.stringify(DEFAULT_RULES));
      openRulesModal();
      saveState();
      renderAll();
      showToast('Restored default Golden Tech IT bonus rules', 'info');
    }

    // Employees Modal
    function openAgentsModal() {
      if (!isAdmin()) return;
      renderAgentsList();
      openModal('agents-modal');
    }

    function renderAgentsList() {
      const container = document.getElementById('agents-list-container');
      container.innerHTML = state.agents.map(agent => `
        <div class="flex items-center justify-between px-4 py-2.5 bg-white hover:bg-slate-50">
          <div>
            <div class="text-sm font-semibold text-slate-900">${agent.name}</div>
            <div class="text-xs text-slate-400">Employee ID: ${agent.empId}</div>
          </div>
          ${state.agents.length > 1 ? `
            <button onclick="removeAgent('${agent.uid}')" title="Remove Employee" class="text-rose-500 hover:text-rose-700 p-1.5 rounded-lg hover:bg-rose-50 transition cursor-pointer">
              <i class="fa-solid fa-trash-can text-xs"></i>
            </button>
          ` : ''}
        </div>
      `).join('');
    }

    function addAgent(e) {
      e.preventDefault();
      if (!isAdmin()) return;
      const nameInput = document.getElementById('new-agent-name');
      const idInput = document.getElementById('new-agent-id');
      const name = nameInput.value.trim();
      const empId = idInput.value.trim();
      if (!name || !empId) return;

      const uid = `ag_${Date.now()}`;
      state.agents.push({ uid, name, empId });
      state.weeks.forEach(w => {
        w.records[uid] = { leads: 0, actualTU: 0, actualOthers: 0 };
      });

      nameInput.value = '';
      idInput.value = '';
      saveState();
      renderAgentsList();
      renderAll();
      showToast(`Added employee ${name} (${empId})`);
    }

    function removeAgent(uid) {
      if (!isAdmin()) return;
      if (state.agents.length <= 1) return;
      const target = state.agents.find(a => a.uid === uid);
      state.agents = state.agents.filter(a => a.uid !== uid);
      state.weeks.forEach(w => {
        delete w.records[uid];
      });
      saveState();
      renderAgentsList();
      renderAll();
      showToast(`Removed ${target ? target.name : 'employee'}`, 'info');
    }

    // Edit Week Modal
    function openEditWeekModal() {
      if (!isAdmin()) return;
      const week = state.weeks.find(w => w.id === state.activeTab);
      if (!week) return;
      document.getElementById('edit-week-name').value = week.name;
      document.getElementById('edit-week-dates').value = week.dates;
      openModal('edit-week-modal');
    }

    function saveWeekMeta(e) {
      e.preventDefault();
      if (!isAdmin()) return;
      const week = state.weeks.find(w => w.id === state.activeTab);
      if (!week) return;
      week.name = document.getElementById('edit-week-name').value.trim() || week.name;
      week.dates = document.getElementById('edit-week-dates').value.trim() || week.dates;
      saveState();
      closeModal('edit-week-modal');
      renderAll();
      showToast('Updated week details');
    }

    // Reset Modal
    function openResetModal() {
      if (!isAdmin()) return;
      openModal('reset-modal');
    }

    function confirmResetDefaults() {
      if (!isAdmin()) return;
      localStorage.removeItem(STORAGE_KEY);
      state = {
        rules: JSON.parse(JSON.stringify(DEFAULT_RULES)),
        agents: JSON.parse(JSON.stringify(DEFAULT_AGENTS)),
        weeks: JSON.parse(JSON.stringify(DEFAULT_WEEKS)),
        activeTab: 'dec_w1',
        calendarCollapsed: false
      };
      calYear = 2026;
      calMonth = 11;
      saveState();
      closeModal('reset-modal');
      renderAll();
      showToast('Restored all Google Sheet defaults');
    }

    // =========================================================================
    // 7. CSV EXPORT & TOAST NOTIFICATIONS
    // =========================================================================
    function exportCurrentCSV() {
      let csvRows = [];
      let filename = 'GoldenTechIT_Sales_Bonus.csv';

      if (state.activeTab === 'monthly_summary') {
        filename = `GoldenTechIT_${MONTH_SHORT[calMonth]}_${calYear}_Summary.csv`;
        const monthWeeks = getWeeksForSelectedMonth(calYear, calMonth);
        csvRows.push([
          'Employee Name', 'ID', 'Total Leads', 'Target TU', 'Target Others',
          'Total Target', 'Actual TU', 'Actual Others', 'Total Actual',
          'Weeks Achieved', 'Base Bonus (BDT)', 'Extra Bonus (BDT)', 'Total Bonus (BDT)'
        ].join(','));

        state.agents.forEach(a => {
          let leads = 0, tTU = 0, tOth = 0, tTot = 0, aTU = 0, aOth = 0, aTot = 0, wks = 0, bBon = 0, eBon = 0, totBon = 0;
          monthWeeks.forEach(w => {
            const m = calculateAgentMetrics(w.records[a.uid], state.rules);
            leads += m.leads; tTU += m.targetTU; tOth += m.targetOthers; tTot += m.totalTarget;
            aTU += m.actualTU; aOth += m.actualOthers; aTot += m.totalActual;
            if (m.achieved) wks++;
            bBon += m.baseBonus; eBon += m.extraBonus; totBon += m.totalBonus;
          });
          csvRows.push([
            `"${a.name}"`, a.empId, leads, fmt(tTU), fmt(tOth), fmt(tTot),
            fmt(aTU), fmt(aOth), fmt(aTot), `${wks}/${monthWeeks.length}`,
            Math.round(bBon), Math.round(eBon), Math.round(totBon)
          ].join(','));
        });
      } else {
        const week = state.weeks.find(w => w.id === state.activeTab) || getWeeksForSelectedMonth(calYear, calMonth)[0];
        if (!week) return;
        filename = `GoldenTechIT_${week.name.replace(/\s+/g, '_')}.csv`;
        csvRows.push([
          'Employee Name', 'ID', 'Leads Assigned', 'Target TU Sales', 'Target Others Sales',
          'Total Target Sales', 'Actual TU Sales', 'Actual Others Sales', 'Actual Total Sales',
          'Target Status', 'Extra TU Sales', 'Extra Others Sales',
          'Base Bonus (BDT)', 'Extra Sales Bonus (BDT)', 'Total Bonus (BDT)'
        ].join(','));

        state.agents.forEach(a => {
          const m = calculateAgentMetrics(week.records[a.uid], state.rules);
          csvRows.push([
            `"${a.name}"`, a.empId, m.leads, fmt(m.targetTU), fmt(m.targetOthers), fmt(m.totalTarget),
            fmt(m.actualTU), fmt(m.actualOthers), fmt(m.totalActual),
            m.achieved ? 'Achieved' : 'Not Achieved',
            fmt(m.extraTU), fmt(m.extraOthers),
            Math.round(m.baseBonus), Math.round(m.extraBonus), Math.round(m.totalBonus)
          ].join(','));
        });
      }

      const blob = new Blob([csvRows.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const url = URL.createObjectURL(blob);
      const link = document.createElement('a');
      link.href = url;
      link.setAttribute('download', filename);
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
      showToast(`Exported ${filename}`);
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const colors = type === 'info'
        ? 'bg-slate-800 text-white border-slate-700'
        : 'bg-emerald-600 text-white border-emerald-500';
      toast.className = `pointer-events-auto px-4 py-2.5 rounded-xl shadow-lg border text-xs font-semibold flex items-center gap-2 transition-all duration-300 ${colors}`;
      toast.innerHTML = `<i class="fa-solid ${type === 'info' ? 'fa-circle-info' : 'fa-circle-check'}"></i><span>${message}</span>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(6px)';
        setTimeout(() => toast.remove(), 300);
      }, 2800);
    }

    // Initialize Application
    window.addEventListener('DOMContentLoaded', () => {
      detectInitialRole();
      loadState();
      try {
        const params = new URLSearchParams(window.location.search);
        const periodParam = params.get('period');
        if (periodParam && (periodParam === 'monthly_summary' || state.weeks.some(w => w.id === periodParam))) {
          state.activeTab = periodParam;
        }
      } catch (err) {
        // Ignore URL search error
      }
      if (state.activeTab !== 'monthly_summary') {
        const activeWeekObj = state.weeks.find(w => w.id === state.activeTab);
        if (activeWeekObj) syncCalendarToWeek(activeWeekObj);
      }
      renderAll();
    });
  </script>
</body>
</html>
