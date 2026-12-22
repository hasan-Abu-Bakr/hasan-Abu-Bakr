<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>فرسان الفجر - نظام متابعة حضور صلاة الفجر</title>

  <!-- خط القاهرة العربي -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- مكتبة توليد QR -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <!-- مكتبة قراءة الباركود بالكاميرا -->
  <script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js"></script>

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            cairo: ['Cairo', 'sans-serif'],
          },
          colors: {
            navy: {
              bg: '#0b1120',
              card: '#151f32',
              cardHover: '#1c2a44',
              border: '#24324a',
              deep: '#070b14',
            },
            gold: {
              400: '#fbbf24',
              500: '#f59e0b',
              600: '#d97706',
            }
          }
        }
      }
    };
  </script>

  <style>
    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
    html, body {
      font-family: 'Cairo', sans-serif;
      background-color: #0b1120;
      color: #f8fafc;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }
    .app-card {
      background-color: #151f32;
      border: 1px solid #24324a;
      box-shadow: 0 10px 25px -10px rgba(0, 0, 0, 0.55);
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    #qr-reader { border: none !important; }
    #qr-reader video { border-radius: 0.75rem; width: 100% !important; height: auto !important; }
  </style>
</head>
<body class="min-h-screen flex flex-col bg-navy-bg text-slate-100 pb-24">

  <!-- إشعارات عائمة -->
  <div id="toastBox" class="fixed top-4 left-4 right-4 sm:left-auto sm:right-6 z-50 flex flex-col gap-2 max-w-sm pointer-events-none"></div>

  <!-- الرأس العلوي -->
  <header class="sticky top-0 z-30 bg-navy-bg/95 backdrop-blur-md border-b border-navy-border">
    <div class="max-w-3xl mx-auto px-4 py-3 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-gold-400 to-gold-600 flex items-center justify-center text-navy-bg shrink-0 shadow-md">
          <svg class="w-6 h-6" viewBox="0 0 24 24" fill="currentColor">
            <path d="M21 12.79A9 9 0 1 1 11.21 3a7 7 0 0 0 9.79 9.79z"/>
          </svg>
        </div>
        <div class="min-w-0">
          <h1 class="text-xl font-black text-gold-400 leading-tight truncate">فرسان الفجر</h1>
          <div class="flex items-center gap-1.5 text-xs text-slate-300 mt-0.5 flex-wrap">
            <span id="syncDot" class="w-2 h-2 rounded-full bg-amber-400 animate-pulse shrink-0"></span>
            <span id="syncStatusText" class="text-[11px] font-bold text-amber-300 shrink-0">جاري الربط...</span>
            <span class="text-slate-600">•</span>
            <span id="headerDateText" class="truncate">—</span>
          </div>
        </div>
      </div>

      <div class="shrink-0 px-3.5 py-1.5 rounded-full bg-navy-card border border-navy-border text-xs sm:text-sm font-bold text-slate-200 flex items-center gap-1.5">
        <span>حضور اليوم:</span>
        <span id="headerTodayCount" class="text-gold-400 font-black">0</span>
      </div>
    </div>
  </header>

  <!-- المحتوى الرئيسي -->
  <main class="flex-1 max-w-3xl w-full mx-auto px-4 py-5 space-y-5">

    <!-- 1. قسم الطلاب -->
    <section id="view-students" class="space-y-4">
      <div class="grid grid-cols-2 gap-3">
        <div class="app-card rounded-2xl p-4 flex items-center justify-between">
          <div>
            <div class="text-xs text-slate-400 font-semibold">إجمالي المسجلين</div>
            <div id="statTotal" class="text-2xl sm:text-3xl font-black text-white mt-1">0</div>
          </div>
          <div class="w-11 h-11 rounded-xl bg-gold-500/15 border border-gold-500/30 flex items-center justify-center text-gold-400">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
            </svg>
          </div>
        </div>

        <div class="app-card rounded-2xl p-4 flex items-center justify-between">
          <div>
            <div class="text-xs text-slate-400 font-semibold">حاضرون اليوم</div>
            <div id="statPresent" class="text-2xl sm:text-3xl font-black text-emerald-400 mt-1">0</div>
          </div>
          <div class="w-11 h-11 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
        </div>
      </div>

      <!-- أيام المسابقة والتواريخ (مفتوحة بالكامل وبدون قفل) -->
      <div class="app-card rounded-2xl p-4 space-y-3">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <h2 class="text-sm sm:text-base font-extrabold text-gold-400">أيام المسابقة وتواريخها</h2>
            <p class="text-xs text-slate-400">اضغط على أي يوم لتسجيل حضور الطلاب فيه (الافتراضي: اليوم الحالي)</p>
          </div>
          <button
            type="button"
            onclick="selectToday()"
            class="px-3 py-1.5 rounded-xl bg-navy-deep hover:bg-navy-cardHover border border-navy-border text-xs font-bold text-gold-400 cursor-pointer"
          >
            تحديد اليوم
          </button>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 items-end">
          <div>
            <label for="daysCountInput" class="block text-[11px] font-bold text-slate-300 mb-1">عدد أيام المسابقة</label>
            <input
              id="daysCountInput"
              type="number"
              min="1"
              max="365"
              value="30"
              class="w-full px-3 py-2 rounded-xl bg-navy-deep border border-navy-border focus:border-gold-500 focus:outline-none text-sm font-bold text-white"
            />
          </div>
          <div>
            <label for="startDateInput" class="block text-[11px] font-bold text-slate-300 mb-1">تاريخ البداية</label>
            <input
              id="startDateInput"
              type="date"
              class="w-full px-3 py-2 rounded-xl bg-navy-deep border border-navy-border focus:border-gold-500 focus:outline-none text-sm font-semibold text-white"
            />
          </div>
          <div class="col-span-2 sm:col-span-1">
            <button
              type="button"
              onclick="updateSchedule()"
              class="w-full py-2 px-3 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-extrabold text-sm cursor-pointer"
            >
              تطبيق الأيام
            </button>
          </div>
        </div>

        <div id="activeDayBannerText" class="text-xs font-extrabold text-emerald-300 bg-emerald-500/10 border border-emerald-500/25 rounded-xl px-3 py-2">
          اليوم المحدد للتسجيل: —
        </div>

        <div id="daysContainer" class="flex gap-2 overflow-x-auto pb-2 no-scrollbar"></div>
      </div>

      <!-- البحث وتصدير / استيراد -->
      <div class="app-card rounded-2xl p-4 space-y-3">
        <div class="relative">
          <svg class="w-5 h-5 text-slate-400 absolute right-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35M17 11a6 6 0 11-12 0 6 6 0 0112 0z" />
          </svg>
          <input
            id="searchInput"
            type="text"
            oninput="renderStudents()"
            placeholder="ابحث عن اسم طالب..."
            class="w-full pr-11 pl-4 py-3 rounded-xl bg-navy-deep border border-navy-border focus:border-gold-500 focus:outline-none text-sm text-white placeholder:text-slate-500"
          />
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
          <span class="text-xs text-slate-400 font-semibold">نسخة احتياطية / استيراد ملف:</span>
          <div class="flex flex-wrap items-center gap-2">
            <button
              type="button"
              onclick="exportJSON()"
              class="px-3.5 py-2 rounded-xl bg-gold-500/15 hover:bg-gold-500/25 border border-gold-500/40 text-gold-400 text-xs font-extrabold flex items-center gap-1.5 cursor-pointer"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M12 4v12m0 0l-4-4m4 4l4-4" />
              </svg>
              تصدير ملف البيانات
            </button>

            <label class="px-3.5 py-2 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-500/40 text-sky-300 text-xs font-extrabold flex items-center gap-1.5 cursor-pointer">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2M12 16V4m0 0L8 8m4-4l4 4" />
              </svg>
              <span>استيراد / دمج</span>
              <input type="file" accept=".json,application/json" class="hidden" onchange="importJSON(event)" />
            </label>
          </div>
        </div>
      </div>

      <!-- قائمة الطلاب -->
      <div id="studentsList" class="space-y-3"></div>
    </section>

    <!-- 2. قسم إضافة طالب -->
    <section id="view-add" class="hidden space-y-4">
      <div class="app-card rounded-2xl p-5 space-y-4">
        <div>
          <h2 class="text-xl font-black text-gold-400">إضافة طالب جديد</h2>
          <p class="text-xs sm:text-sm text-slate-400 mt-1">
            أدخل اسم الطالب وسيتم حفظه في السحابة ليظهر فوراً عند جميع المشرفين مع بطاقة الباركود
          </p>
        </div>

        <div class="flex flex-col sm:flex-row gap-3">
          <input
            id="studentNameInput"
            type="text"
            placeholder="اكتب اسم الطالب الثلاثي هنا..."
            onkeydown="if(event.key==='Enter') addStudent()"
            class="flex-1 px-4 py-3.5 rounded-xl bg-navy-deep border border-navy-border focus:border-gold-500 focus:outline-none text-sm sm:text-base text-white placeholder:text-slate-500"
          />
          <button
            type="button"
            onclick="addStudent()"
            class="px-6 py-3.5 rounded-xl bg-gradient-to-l from-gold-400 to-gold-500 hover:from-gold-300 hover:to-gold-400 text-navy-bg font-black text-sm sm:text-base shadow-lg cursor-pointer shrink-0"
          >
            + إنشاء الباركود
          </button>
        </div>

        <div id="duplicateAlert" class="hidden px-4 py-3 rounded-xl bg-rose-950/70 border border-rose-500/50 text-rose-200 text-xs sm:text-sm font-bold"></div>
      </div>

      <!-- بطاقات الجلسة الحالية فقط -->
      <div id="newCardPreview" class="hidden app-card rounded-2xl p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
          <div>
            <div class="text-xs font-bold text-emerald-400">✓ بطاقات المضافين في الجلسة الحالية</div>
            <div id="sessionCardsCount" class="text-[11px] text-slate-400 mt-0.5">0 بطاقة جديدة</div>
          </div>
          <div class="flex items-center gap-2">
            <button
              type="button"
              onclick="stepSessionCard(1)"
              class="px-3 py-1.5 rounded-xl bg-navy-deep hover:bg-navy-cardHover border border-navy-border text-xs font-extrabold text-gold-400 cursor-pointer"
            >
              السابق →
            </button>
            <button
              type="button"
              onclick="stepSessionCard(-1)"
              class="px-3 py-1.5 rounded-xl bg-navy-deep hover:bg-navy-cardHover border border-navy-border text-xs font-extrabold text-gold-400 cursor-pointer"
            >
              ← التالي
            </button>
            <button
              type="button"
              onclick="clearSessionCards()"
              class="px-2.5 py-1.5 rounded-xl bg-rose-950/50 hover:bg-rose-900/70 border border-rose-800/40 text-rose-300 text-[11px] font-bold cursor-pointer"
            >
              مسح القائمة
            </button>
          </div>
        </div>

        <div id="sessionTabsStrip" class="flex gap-2 overflow-x-auto pb-1 no-scrollbar"></div>
        <div id="inlineCardBox" class="flex justify-center"></div>

        <div class="flex justify-center">
          <button
            id="inlineDownloadBtn"
            type="button"
            class="px-5 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-extrabold text-sm cursor-pointer"
          >
            تحميل البطاقة (PNG)
          </button>
        </div>
      </div>
    </section>

    <!-- 3. قسم تسجيل الحضور -->
    <section id="view-scan" class="hidden space-y-4">
      <div class="app-card rounded-2xl p-4 border-r-4 border-r-gold-500 flex flex-wrap items-center justify-between gap-2">
        <div>
          <div class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
            <span id="scanDayLabel" class="text-sm sm:text-base font-extrabold text-white">اليوم المحدد: —</span>
          </div>
          <p class="text-xs text-slate-400 mt-0.5">يتبدل اليوم تلقائياً عند الساعة 12:00 منتصف الليل حسب ساعة الجهاز</p>
        </div>
        <span id="liveClock" class="font-mono text-sm font-extrabold text-gold-400 bg-navy-deep px-3 py-1.5 rounded-xl border border-navy-border">
          00:00:00
        </span>
      </div>

      <div class="app-card rounded-2xl p-5 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-3">
          <div>
            <h2 class="text-lg font-black text-white flex items-center gap-2">
              <span class="w-2.5 h-2.5 rounded-full bg-gold-400"></span>
              <span>ماسح باركود الحضور</span>
            </h2>
            <p class="text-xs text-slate-400 mt-0.5">وجّه الكاميرا نحو بطاقة الطالب؛ تبقى الكاميرا مفتوحة للمسح المتتالي</p>
          </div>
          <button
            id="camToggleBtn"
            type="button"
            onclick="toggleCamera()"
            class="px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-extrabold text-xs sm:text-sm flex items-center gap-1.5 cursor-pointer shrink-0"
          >
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z" />
            </svg>
            <span id="camToggleLabel">تشغيل الكاميرا</span>
          </button>
        </div>

        <div class="rounded-2xl border-2 border-dashed border-navy-border bg-navy-deep/70 p-4 min-h-[240px] flex flex-col items-center justify-center text-center">
          <div id="qr-reader" class="w-full max-w-sm hidden"></div>
          <div id="camIdleBox" class="space-y-3 py-4">
            <div class="w-16 h-16 rounded-2xl bg-navy-card border border-navy-border flex items-center justify-center mx-auto text-gold-400">
              <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v1m6 11h2m-6 0h-2v4m0-11v3m0 0h.01M12 12h4.01M16 20h4M4 12h4m12 0h.01M5 8h2a1 1 0 001-1V5a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1zm12 0h2a1 1 0 001-1V5a1 1 0 00-1-1h-2a1 1 0 00-1 1v2a1 1 0 001 1zM5 20h2a1 1 0 001-1v-2a1 1 0 00-1-1H5a1 1 0 00-1 1v2a1 1 0 001 1z" />
              </svg>
            </div>
            <div>
              <h3 class="text-base font-extrabold text-white">الكاميرا متوقفة حالياً</h3>
              <p class="text-xs text-slate-400 max-w-xs mx-auto mt-1">
                اضغط على زر "تشغيل الكاميرا" بالأعلى واسمح للمتصفح بالوصول للكاميرا لبدء مسح بطاقات الطلاب
              </p>
            </div>
            <button
              type="button"
              onclick="toggleCamera()"
              class="px-5 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-black text-sm cursor-pointer"
            >
              افتح الكاميرا الآن
            </button>
          </div>
        </div>
      </div>

      <div class="app-card rounded-2xl p-5 space-y-4">
        <div class="flex items-center justify-between gap-2">
          <h3 id="scanLogTitle" class="text-base sm:text-lg font-black text-gold-400">سجل حضور اليوم المباشر</h3>
          <span id="scanLogBadge" class="px-3 py-1 rounded-full bg-emerald-500/15 border border-emerald-500/30 text-emerald-300 text-xs font-extrabold">
            0 طلاب
          </span>
        </div>
        <div id="scanLogList" class="space-y-2.5"></div>
      </div>
    </section>
  </main>

  <!-- شريط التنقل السفلي -->
  <nav class="fixed bottom-0 left-0 right-0 z-40 bg-navy-deep/95 backdrop-blur-md border-t border-navy-border">
    <div class="max-w-3xl mx-auto grid grid-cols-3 h-16">
      <button
        id="tabBtn-students"
        type="button"
        onclick="switchView('students')"
        class="flex flex-col items-center justify-center gap-1 text-gold-400 font-bold text-xs cursor-pointer"
      >
        <div class="relative">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <span id="navCountBadge" class="absolute -top-1.5 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-gold-500 text-navy-bg text-[10px] font-black flex items-center justify-center">
            0
          </span>
        </div>
        <span>الطلاب</span>
      </button>

      <button
        id="tabBtn-add"
        type="button"
        onclick="switchView('add')"
        class="flex flex-col items-center justify-center gap-1 text-slate-400 hover:text-slate-200 font-bold text-xs cursor-pointer"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M18 9v3m0 0v3m0-3h3m-3 0h-3m-2-5a4 4 0 11-8 0 4 4 0 018 0zM3 20a6 6 0 0112 0v1H3v-1z" />
        </svg>
        <span>إضافة طالب</span>
      </button>

      <button
        id="tabBtn-scan"
        type="button"
        onclick="switchView('scan')"
        class="flex flex-col items-center justify-center gap-1 text-slate-400 hover:text-slate-200 font-bold text-xs cursor-pointer"
      >
        <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 8V6a2 2 0 012-2h2M4 16v2a2 2 0 002 2h2m8-16h2a2 2 0 012 2v2m-4 12h2a2 2 0 002-2v-2M9 12h6" />
        </svg>
        <span>تسجيل الحضور</span>
      </button>
    </div>
  </nav>

  <!-- نافذة عرض البطاقة -->
  <div id="cardModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="app-card rounded-3xl max-w-sm w-full p-5 text-center space-y-4 relative">
      <button
        type="button"
        onclick="closeCardModal()"
        class="absolute top-4 left-4 w-8 h-8 rounded-full bg-navy-deep hover:bg-navy-cardHover text-slate-300 flex items-center justify-center font-bold cursor-pointer"
      >
        ✕
      </button>
      <div class="pt-1">
        <span class="text-[11px] font-bold px-3 py-1 rounded-full bg-gold-500/15 text-gold-400 border border-gold-500/30">
          بطاقة فرسان الفجر
        </span>
      </div>
      <div id="modalCardMount" class="flex justify-center"></div>
      <div class="flex gap-2.5">
        <button
          id="modalDownloadBtn"
          type="button"
          class="flex-1 py-2.5 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-black text-sm cursor-pointer"
        >
          تحميل البطاقة
        </button>
        <button
          type="button"
          onclick="closeCardModal()"
          class="px-5 py-2.5 rounded-xl bg-navy-deep hover:bg-navy-cardHover text-slate-200 font-bold text-sm border border-navy-border cursor-pointer"
        >
          إغلاق
        </button>
      </div>
    </div>
  </div>

  <!-- نافذة تأكيد الحذف -->
  <div id="confirmDeleteModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4">
    <div class="app-card rounded-2xl max-w-xs w-full p-5 text-center space-y-4">
      <div class="w-12 h-12 rounded-full bg-rose-500/15 border border-rose-500/30 text-rose-400 flex items-center justify-center mx-auto text-xl font-black">
        !
      </div>
      <div>
        <h3 class="text-base font-black text-white">حذف الطالب؟</h3>
        <p id="deleteTargetName" class="text-xs text-slate-400 mt-1"></p>
      </div>
      <div class="flex gap-2">
        <button
          id="confirmDeleteAction"
          type="button"
          class="flex-1 py-2.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-sm cursor-pointer"
        >
          نعم، حذف
        </button>
        <button
          type="button"
          onclick="closeDeleteModal()"
          class="flex-1 py-2.5 rounded-xl bg-navy-deep hover:bg-navy-cardHover text-slate-200 font-bold text-sm border border-navy-border cursor-pointer"
        >
          إلغاء
        </button>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // التخزين المحلي الاحتياطي + حالة التطبيق + الربط مع Firebase Realtime DB
    // =========================================================================
    const LS_STUDENTS = 'fajr_knights_students_v1';
    const LS_SETTINGS = 'fajr_knights_settings_v1';
    const IDB_NAME = 'FajrKnightsDB';
    const IDB_STORE = 'store';

    let students = [];
    let settings = { contestDays: 30, startDate: null };
    let selectedDayKey = null;
    let trackedTodayKey = null;
    let scannerObj = null;
    let cameraRunning = false;
    let lastCode = '';
    let lastScanTime = 0;
    let sessionAddedStudents = [];
    let activeSessionCardIndex = 0;

    function setSyncStatus(state, label) {
      const dot = document.getElementById('syncDot');
      const txt = document.getElementById('syncStatusText');
      if (!dot || !txt) return;
      if (state === 'online') {
        dot.className = 'w-2 h-2 rounded-full bg-emerald-400 shrink-0';
        txt.className = 'text-[11px] font-bold text-emerald-300 shrink-0';
        txt.textContent = label || 'متصل سحابياً';
      } else if (state === 'error') {
        dot.className = 'w-2 h-2 rounded-full bg-rose-400 shrink-0';
        txt.className = 'text-[11px] font-bold text-rose-300 shrink-0';
        txt.textContent = label || 'غير متصل (حفظ محلي)';
      } else {
        dot.className = 'w-2 h-2 rounded-full bg-amber-400 animate-pulse shrink-0';
        txt.className = 'text-[11px] font-bold text-amber-300 shrink-0';
        txt.textContent = label || 'جاري الربط...';
      }
    }

    function showToast(msg, type = 'info') {
      const box = document.getElementById('toastBox');
      if (!box) return;
      const el = document.createElement('div');
      const cls =
        type === 'success' ? 'bg-emerald-950/95 border-emerald-500/60 text-emerald-200' :
        type === 'error' ? 'bg-rose-950/95 border-rose-500/60 text-rose-200' :
        'bg-navy-card/95 border-gold-500/50 text-slate-100';
      el.className = `px-4 py-3 rounded-2xl border shadow-xl text-xs sm:text-sm font-bold ${cls}`;
      el.textContent = msg;
      box.appendChild(el);
      setTimeout(() => { if (el.parentNode) el.parentNode.removeChild(el); }, 3200);
    }

    function dateToKey(d) {
      const y = d.getFullYear();
      const m = String(d.getMonth() + 1).padStart(2, '0');
      const day = String(d.getDate()).padStart(2, '0');
      return `${y}-${m}-${day}`;
    }

    function keyToDate(key) {
      const [y, m, d] = key.split('-').map(Number);
      return new Date(y, m - 1, d);
    }

    function getTodayKey() {
      return dateToKey(new Date());
    }

    const ARABIC_DAYS = ['الأحد', 'الاثنين', 'الثلاثاء', 'الأربعاء', 'الخميس', 'الجمعة', 'السبت'];
    const ARABIC_MONTHS = ['يناير', 'فبراير', 'مارس', 'أبريل', 'مايو', 'يونيو', 'يوليو', 'أغسطس', 'سبتمبر', 'أكتوبر', 'نوفمبر', 'ديسمبر'];

    function toArDigits(str) {
      return String(str).replace(/\d/g, d => '٠١٢٣٤٥٦٧٨٩'[d]);
    }

    function getArabicDayName(key) {
      return ARABIC_DAYS[keyToDate(key).getDay()];
    }

    function formatShortDate(key) {
      const d = keyToDate(key);
      return `${String(d.getDate()).padStart(2, '0')}/${String(d.getMonth() + 1).padStart(2, '0')}`;
    }

    function formatHeaderArabic(key) {
      const d = keyToDate(key);
      return `${ARABIC_DAYS[d.getDay()]}، ${toArDigits(d.getDate())} ${ARABIC_MONTHS[d.getMonth()]} ${toArDigits(d.getFullYear())}`;
    }

    function normalizeStudent(raw) {
      if (!raw || typeof raw !== 'object') return null;
      const name = String(raw.name || '').trim();
      if (!name) return null;
      const id = String(raw.id || '').trim() || ('FAJR-' + Math.random().toString(36).slice(2, 10).toUpperCase());
      const createdAt = Number(raw.createdAt) || 0;

      let dateSet = new Set();
      if (Array.isArray(raw.attendanceDates)) {
        raw.attendanceDates.forEach(x => {
          if (typeof x === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(x)) dateSet.add(x);
        });
      }
      if (raw.attendance && typeof raw.attendance === 'object') {
        Object.keys(raw.attendance).forEach(k => {
          if (raw.attendance[k] && /^\d{4}-\d{2}-\d{2}$/.test(k)) dateSet.add(k);
        });
      }
      return { id, name, createdAt, attendanceDates: Array.from(dateSet).sort() };
    }

    function studentToCloud(st) {
      const attendance = {};
      (st.attendanceDates || []).forEach(d => { attendance[d] = true; });
      return {
        id: st.id,
        name: st.name,
        createdAt: Number(st.createdAt) || Date.now(),
        attendance
      };
    }

    function openIDB() {
      return new Promise((resolve) => {
        if (!('indexedDB' in window)) return resolve(null);
        try {
          const req = indexedDB.open(IDB_NAME, 1);
          req.onupgradeneeded = () => {
            if (!req.result.objectStoreNames.contains(IDB_STORE)) {
              req.result.createObjectStore(IDB_STORE);
            }
          };
          req.onsuccess = () => resolve(req.result);
          req.onerror = () => resolve(null);
        } catch {
          resolve(null);
        }
      });
    }

    async function saveToIDB(payload) {
      const db = await openIDB();
      if (!db) return;
      try {
        const tx = db.transaction(IDB_STORE, 'readwrite');
        tx.objectStore(IDB_STORE).put(payload, 'backup');
      } catch {}
    }

    async function readFromIDB() {
      const db = await openIDB();
      if (!db) return null;
      return new Promise((resolve) => {
        try {
          const tx = db.transaction(IDB_STORE, 'readonly');
          const req = tx.objectStore(IDB_STORE).get('backup');
          req.onsuccess = () => resolve(req.result || null);
          req.onerror = () => resolve(null);
        } catch {
          resolve(null);
        }
      });
    }

    function saveData() {
      const payload = { students, settings, updatedAt: Date.now() };
      try {
        localStorage.setItem(LS_STUDENTS, JSON.stringify(students));
        localStorage.setItem(LS_SETTINGS, JSON.stringify(settings));
      } catch {}
      saveToIDB(payload);
    }

    function applyCloudStudents(cloudObj) {
      const list = [];
      if (cloudObj && typeof cloudObj === 'object') {
        Object.keys(cloudObj).forEach(key => {
          const item = cloudObj[key];
          if (!item || typeof item !== 'object') return;
          const norm = normalizeStudent({ ...item, id: item.id || key });
          if (norm) list.push(norm);
        });
      }
      // الأحدث أولاً
      list.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
      students = list;
      saveData();
      renderAll();
    }

    function applyCloudSettings(cloudSettings) {
      if (!cloudSettings || typeof cloudSettings !== 'object') return;
      const days = Number(cloudSettings.contestDays);
      const start = cloudSettings.startDate;
      if (days >= 1 && days <= 365) {
        settings.contestDays = days;
        const daysInput = document.getElementById('daysCountInput');
        if (daysInput) daysInput.value = days;
      }
      if (typeof start === 'string' && /^\d{4}-\d{2}-\d{2}$/.test(start)) {
        settings.startDate = start;
        const startInput = document.getElementById('startDateInput');
        if (startInput) startInput.value = start;
      }
      saveData();
      renderAll();
    }

    async function loadInitialData() {
      const todayKey = getTodayKey();
      trackedTodayKey = todayKey;
      selectedDayKey = todayKey;

      let loadedStudents = null;
      let loadedSettings = null;

      try {
        const rawS = localStorage.getItem(LS_STUDENTS);
        const rawCfg = localStorage.getItem(LS_SETTINGS);
        if (rawS) loadedStudents = JSON.parse(rawS);
        if (rawCfg) loadedSettings = JSON.parse(rawCfg);
      } catch {}

      if (!Array.isArray(loadedStudents)) {
        const idbData = await readFromIDB();
        if (idbData && Array.isArray(idbData.students)) {
          loadedStudents = idbData.students;
          loadedSettings = idbData.settings || loadedSettings;
        }
      }

      students = Array.isArray(loadedStudents) ? loadedStudents.map(normalizeStudent).filter(Boolean) : [];
      settings = {
        contestDays: (loadedSettings && Number(loadedSettings.contestDays) > 0) ? Number(loadedSettings.contestDays) : 30,
        startDate: (loadedSettings && /^\d{4}-\d{2}-\d{2}$/.test(loadedSettings.startDate || '')) ? loadedSettings.startDate : todayKey
      };

      document.getElementById('daysCountInput').value = settings.contestDays;
      document.getElementById('startDateInput').value = settings.startDate;
      saveData();
      renderAll();

      if (window.FajrCloud && typeof window.FajrCloud.init === 'function') {
        window.FajrCloud.init();
      }
    }

    // =========================================================================
    // التنقل بين الأقسام
    // =========================================================================
    function switchView(viewName) {
      ['students', 'add', 'scan'].forEach(v => {
        document.getElementById(`view-${v}`).classList.toggle('hidden', v !== viewName);
        const btn = document.getElementById(`tabBtn-${v}`);
        if (v === viewName) {
          btn.classList.remove('text-slate-400', 'hover:text-slate-200');
          btn.classList.add('text-gold-400');
        } else {
          btn.classList.remove('text-gold-400');
          btn.classList.add('text-slate-400', 'hover:text-slate-200');
        }
      });
      if (viewName !== 'scan' && cameraRunning) {
        toggleCamera();
      }
      renderAll();
    }

    // =========================================================================
    // جدولة الأيام (مفتوحة بالكامل بدون قفل + متزامنة سحابياً)
    // =========================================================================
    function buildDaysArray() {
      const start = keyToDate(settings.startDate || getTodayKey());
      const count = Math.max(1, Math.min(365, Number(settings.contestDays) || 30));
      const todayKey = getTodayKey();
      const list = [];
      for (let i = 0; i < count; i++) {
        const d = new Date(start.getFullYear(), start.getMonth(), start.getDate() + i);
        const key = dateToKey(d);
        list.push({
          dayNum: i + 1,
          key,
          dayName: getArabicDayName(key),
          shortDate: formatShortDate(key),
          isToday: key === todayKey
        });
      }
      return list;
    }

    function updateSchedule() {
      const daysVal = parseInt(document.getElementById('daysCountInput').value, 10);
      const startVal = document.getElementById('startDateInput').value;
      if (!daysVal || daysVal < 1 || daysVal > 365) {
        showToast('أدخل عدد أيام بين 1 و 365.', 'error');
        return;
      }
      settings.contestDays = daysVal;
      if (startVal && /^\d{4}-\d{2}-\d{2}$/.test(startVal)) {
        settings.startDate = startVal;
      }
      const list = buildDaysArray();
      if (!list.some(x => x.key === selectedDayKey)) {
        const t = list.find(x => x.isToday);
        selectedDayKey = t ? t.key : list[0].key;
      }
      saveData();
      if (window.FajrCloud) window.FajrCloud.saveSettings(settings);
      renderAll();
      showToast('تم تحديث أيام المسابقة للجميع.', 'success');
    }

    function selectDay(key) {
      selectedDayKey = key;
      renderAll();
      showToast(`تم اختيار ${getArabicDayName(key)} (${formatShortDate(key)}) للتسجيل`, 'info');
    }

    function selectToday() {
      selectedDayKey = getTodayKey();
      renderAll();
    }

    // =========================================================================
    // إضافة طالب جديد + منع التكرار المطابق فقط + المزامنة الفورية
    // =========================================================================
    function addStudent() {
      const input = document.getElementById('studentNameInput');
      const alertBox = document.getElementById('duplicateAlert');
      const name = (input.value || '').trim();
      alertBox.classList.add('hidden');
      alertBox.textContent = '';

      if (!name) {
        showToast('يرجى كتابة اسم الطالب أولاً.', 'error');
        input.focus();
        return;
      }

      const exactExists = students.some(s => s.name.trim() === name);
      if (exactExists) {
        alertBox.textContent = `الاسم "${name}" مسجل مسبقاً بالفعل! (إذا كان طالباً آخر بكتابة مختلفة ولو بحرف واحد يمكنك إضافته).`;
        alertBox.classList.remove('hidden');
        showToast('هذا الاسم مسجل مسبقاً.', 'error');
        return;
      }

      const now = Date.now();
      const id = 'FAJR-' + now.toString(36).toUpperCase() + '-' + Math.random().toString(36).slice(2, 6).toUpperCase();
      const student = { id, name, createdAt: now, attendanceDates: [] };
      students.unshift(student);
      saveData();
      renderAll();

      if (window.FajrCloud) {
        window.FajrCloud.upsertStudent(student);
      }

      input.value = '';
      sessionAddedStudents.unshift(student);
      activeSessionCardIndex = 0;
      renderSessionCards();
      showToast(`تم تسجيل "${name}" ومزامنته مع الجميع بنجاح.`, 'success');
    }

    function selectSessionCard(index) {
      if (index < 0 || index >= sessionAddedStudents.length) return;
      activeSessionCardIndex = index;
      renderSessionCards();
    }

    function stepSessionCard(delta) {
      if (!sessionAddedStudents.length) return;
      const len = sessionAddedStudents.length;
      activeSessionCardIndex = (activeSessionCardIndex + delta + len) % len;
      renderSessionCards();
    }

    function clearSessionCards() {
      sessionAddedStudents = [];
      activeSessionCardIndex = 0;
      document.getElementById('newCardPreview').classList.add('hidden');
      document.getElementById('inlineCardBox').innerHTML = '';
      document.getElementById('sessionTabsStrip').innerHTML = '';
    }

    function renderSessionCards() {
      const preview = document.getElementById('newCardPreview');
      const countEl = document.getElementById('sessionCardsCount');
      const stripEl = document.getElementById('sessionTabsStrip');
      const cardBox = document.getElementById('inlineCardBox');
      const dlBtn = document.getElementById('inlineDownloadBtn');

      if (!sessionAddedStudents.length) {
        preview.classList.add('hidden');
        return;
      }

      if (activeSessionCardIndex >= sessionAddedStudents.length) {
        activeSessionCardIndex = 0;
      }

      preview.classList.remove('hidden');
      countEl.textContent = `${sessionAddedStudents.length} ${sessionAddedStudents.length === 1 ? 'بطاقة جديدة في هذه الجلسة' : 'بطاقات جديدة في هذه الجلسة'}`;

      stripEl.innerHTML = sessionAddedStudents.map((st, idx) => {
        const active = idx === activeSessionCardIndex;
        const cls = active
          ? 'bg-gold-500 text-navy-bg border-gold-400 font-black'
          : 'bg-navy-deep text-slate-300 border-navy-border hover:border-gold-500/50 font-bold';
        return `
          <button
            type="button"
            onclick="selectSessionCard(${idx})"
            class="shrink-0 px-3 py-1.5 rounded-xl border text-xs cursor-pointer flex items-center gap-1.5 ${cls}"
          >
            <span>#${idx + 1}</span>
            <span class="truncate max-w-[120px]">${escapeHtml(st.name)}</span>
          </button>
        `;
      }).join('');

      const currentStudent = sessionAddedStudents[activeSessionCardIndex];
      renderOriginalCard(cardBox, currentStudent);
      dlBtn.onclick = () => downloadOriginalCard(currentStudent);
    }

    function drawRoundRect(ctx, x, y, w, h, r) {
      ctx.beginPath();
      ctx.moveTo(x + r, y);
      ctx.lineTo(x + w - r, y);
      ctx.quadraticCurveTo(x + w, y, x + w, y + r);
      ctx.lineTo(x + w, y + h - r);
      ctx.quadraticCurveTo(x + w, y + h, x + w - r, y + h);
      ctx.lineTo(x + r, y + h);
      ctx.quadraticCurveTo(x, y + h, x, y + h - r);
      ctx.lineTo(x, y + r);
      ctx.quadraticCurveTo(x, y, x + r, y);
      ctx.closePath();
    }

    function createCardCanvas(student) {
      return new Promise((resolve) => {
        const temp = document.createElement('div');
        temp.style.position = 'fixed';
        temp.style.left = '-9999px';
        document.body.appendChild(temp);

        try {
          new QRCode(temp, {
            text: student.id,
            width: 360,
            height: 360,
            colorDark: '#0b1120',
            colorLight: '#ffffff',
            correctLevel: QRCode.CorrectLevel.H
          });

          setTimeout(() => {
            const qrCanvas = temp.querySelector('canvas');
            const qrImg = temp.querySelector('img');
            const W = 700, H = 980;
            const canvas = document.createElement('canvas');
            canvas.width = W;
            canvas.height = H;
            const ctx = canvas.getContext('2d');

            const grad = ctx.createLinearGradient(0, 0, 0, H);
            grad.addColorStop(0, '#0c1631');
            grad.addColorStop(0.5, '#0a1228');
            grad.addColorStop(1, '#070d1f');
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, W, H);

            [[95,78,2.5],[148,120,1.8],[560,112,3],[612,145,1.8],[635,310,2.2],[118,882,3],[590,870,2]].forEach(([sx,sy,sr]) => {
              ctx.fillStyle = 'rgba(245, 176, 20, 0.42)';
              ctx.beginPath();
              ctx.arc(sx, sy, sr, 0, Math.PI * 2);
              ctx.fill();
            });

            drawRoundRect(ctx, 16, 16, W - 32, H - 32, 34);
            ctx.strokeStyle = '#f5b014';
            ctx.lineWidth = 6;
            ctx.stroke();

            drawRoundRect(ctx, 34, 34, W - 68, H - 68, 26);
            ctx.strokeStyle = 'rgba(245, 176, 20, 0.55)';
            ctx.lineWidth = 2;
            ctx.stroke();

            ctx.textAlign = 'center';
            ctx.fillStyle = '#f5b014';
            ctx.font = 'bold 54px Cairo, sans-serif';
            ctx.fillText('✦ فرسان الفجر ✦', W / 2, 128);

            ctx.fillStyle = '#cbd5e1';
            ctx.font = '600 23px Cairo, sans-serif';
            ctx.fillText('بطاقة الحضور الرسمية لصلاة الفجر', W / 2, 174);

            const boxS = 468, boxX = (W - boxS) / 2, boxY = 222;
            drawRoundRect(ctx, boxX, boxY, boxS, boxS, 32);
            ctx.fillStyle = '#ffffff';
            ctx.fill();
            ctx.strokeStyle = '#f5b014';
            ctx.lineWidth = 6;
            ctx.stroke();

            const qrS = 398, qrX = (W - qrS) / 2, qrY = boxY + (boxS - qrS) / 2;
            if (qrCanvas) ctx.drawImage(qrCanvas, qrX, qrY, qrS, qrS);
            else if (qrImg) ctx.drawImage(qrImg, qrX, qrY, qrS, qrS);

            const bw = 152, bh = 44, bx = (W - bw) / 2, by = boxY + (boxS - bh) / 2;
            drawRoundRect(ctx, bx, by, bw, bh, 12);
            ctx.fillStyle = '#0b132b';
            ctx.fill();
            ctx.strokeStyle = '#f5b014';
            ctx.lineWidth = 2.5;
            ctx.stroke();

            ctx.fillStyle = '#f5b014';
            ctx.font = 'bold 21px Cairo, sans-serif';
            ctx.fillText('فرسان الفجر', W / 2, by + 29);

            drawRoundRect(ctx, 64, 738, W - 128, 128, 20);
            ctx.fillStyle = '#2a2824';
            ctx.fill();
            ctx.strokeStyle = '#f5b014';
            ctx.lineWidth = 2.5;
            ctx.stroke();

            ctx.fillStyle = '#f5b014';
            ctx.font = 'bold 23px Cairo, sans-serif';
            ctx.fillText('اسم الفارس', W / 2, 780);

            ctx.fillStyle = '#ffffff';
            ctx.font = 'bold 38px Cairo, sans-serif';
            ctx.fillText(student.name, W / 2, 833);

            ctx.fillStyle = '#64748b';
            ctx.font = '600 18px monospace';
            ctx.fillText(student.id, W / 2, 916);

            if (temp.parentNode) document.body.removeChild(temp);
            resolve(canvas);
          }, 120);
        } catch {
          if (temp.parentNode) document.body.removeChild(temp);
          resolve(null);
        }
      });
    }

    async function renderOriginalCard(mount, student) {
      mount.innerHTML = `<div class="text-xs text-gold-400 py-6 font-bold">جاري تجهيز البطاقة...</div>`;
      const canvas = await createCardCanvas(student);
      mount.innerHTML = '';
      if (canvas) {
        const img = document.createElement('img');
        img.src = canvas.toDataURL('image/png');
        img.alt = `بطاقة ${student.name}`;
        img.className = 'w-full max-w-[280px] h-auto rounded-2xl shadow-xl mx-auto';
        mount.appendChild(img);
      } else {
        mount.innerHTML = `<div class="text-xs font-mono p-3 border border-slate-600 rounded">${escapeHtml(student.id)}</div>`;
      }
    }

    async function downloadOriginalCard(student) {
      const canvas = await createCardCanvas(student);
      if (!canvas) return showToast('تعذر تحميل البطاقة.', 'error');
      const a = document.createElement('a');
      a.download = `بطاقة_${student.name.replace(/[\\/:*?"<>|]/g, '_')}.png`;
      a.href = canvas.toDataURL('image/png');
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      showToast('تم تحميل البطاقة بنجاح.', 'success');
    }

    function openCardModal(studentId) {
      const st = students.find(s => s.id === studentId);
      if (!st) return;
      renderOriginalCard(document.getElementById('modalCardMount'), st);
      document.getElementById('modalDownloadBtn').onclick = () => downloadOriginalCard(st);
      const m = document.getElementById('cardModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeCardModal() {
      const m = document.getElementById('cardModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    // =========================================================================
    // تسجيل الحضور المباشر والباركود وحذف الطالب (متزامن سحابياً)
    // =========================================================================
    function toggleAttendance(studentId) {
      const st = students.find(s => s.id === studentId);
      if (!st) return;
      const dayKey = selectedDayKey || getTodayKey();
      const idx = st.attendanceDates.indexOf(dayKey);
      const label = `${getArabicDayName(dayKey)} ${formatShortDate(dayKey)}`;
      const isNowPresent = idx === -1;

      if (isNowPresent) {
        st.attendanceDates.push(dayKey);
        st.attendanceDates.sort();
        showToast(`تم تسجيل حضور "${st.name}" في ${label} ✓`, 'success');
      } else {
        st.attendanceDates.splice(idx, 1);
        showToast(`تم إلغاء تسجيل "${st.name}" من ${label}`, 'info');
      }
      saveData();
      renderAll();

      if (window.FajrCloud) {
        window.FajrCloud.setAttendance(st.id, dayKey, isNowPresent);
      }
    }

    function askDeleteStudent(studentId) {
      const st = students.find(s => s.id === studentId);
      if (!st) return;
      document.getElementById('deleteTargetName').textContent = st.name;
      document.getElementById('confirmDeleteAction').onclick = () => {
        students = students.filter(x => x.id !== studentId);
        saveData();
        if (window.FajrCloud) window.FajrCloud.deleteStudent(studentId);
        closeDeleteModal();
        renderAll();
        showToast('تم حذف الطالب من جميع الأجهزة.', 'info');
      };
      const m = document.getElementById('confirmDeleteModal');
      m.classList.remove('hidden');
      m.classList.add('flex');
    }

    function closeDeleteModal() {
      const m = document.getElementById('confirmDeleteModal');
      m.classList.add('hidden');
      m.classList.remove('flex');
    }

    function markScannedId(raw) {
      const code = String(raw || '').trim();
      if (!code) return;
      const now = Date.now();
      if (code === lastCode && now - lastScanTime < 2200) return;
      lastCode = code;
      lastScanTime = now;

      const st = students.find(s => s.id === code || s.id.toLowerCase() === code.toLowerCase());
      if (!st) {
        showToast('الباركود غير مطابق لأي طالب مسجل.', 'error');
        return;
      }
      const dayKey = selectedDayKey || getTodayKey();
      const label = `${getArabicDayName(dayKey)} ${formatShortDate(dayKey)}`;
      if (st.attendanceDates.includes(dayKey)) {
        showToast(`"${st.name}" مسجل بالفعل في ${label}.`, 'info');
        return;
      }
      st.attendanceDates.push(dayKey);
      st.attendanceDates.sort();
      saveData();
      renderAll();

      if (window.FajrCloud) {
        window.FajrCloud.setAttendance(st.id, dayKey, true);
      }
      showToast(`✓ تم تسجيل حضور "${st.name}" في ${label}!`, 'success');
    }

    async function toggleCamera() {
      const reader = document.getElementById('qr-reader');
      const idle = document.getElementById('camIdleBox');
      const label = document.getElementById('camToggleLabel');
      const btn = document.getElementById('camToggleBtn');

      if (!cameraRunning) {
        if (typeof Html5Qrcode === 'undefined') {
          showToast('مكتبة الكاميرا لم تُحمّل.', 'error');
          return;
        }
        idle.classList.add('hidden');
        reader.classList.remove('hidden');
        label.textContent = 'إيقاف الكاميرا';
        btn.className = 'px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs sm:text-sm flex items-center gap-1.5 cursor-pointer shrink-0';

        try {
          scannerObj = new Html5Qrcode('qr-reader');
          await scannerObj.start(
            { facingMode: 'environment' },
            { fps: 10, qrbox: { width: 220, height: 220 } },
            (decoded) => markScannedId(decoded),
            () => {}
          );
          cameraRunning = true;
        } catch {
          reader.classList.add('hidden');
          idle.classList.remove('hidden');
          label.textContent = 'تشغيل الكاميرا';
          btn.className = 'px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-extrabold text-xs sm:text-sm flex items-center gap-1.5 cursor-pointer shrink-0';
          showToast('تعذر تشغيل الكاميرا؛ تأكد من السماح بالوصول.', 'error');
        }
      } else {
        try {
          if (scannerObj) {
            await scannerObj.stop();
            await scannerObj.clear();
          }
        } catch {}
        cameraRunning = false;
        reader.classList.add('hidden');
        idle.classList.remove('hidden');
        label.textContent = 'تشغيل الكاميرا';
        btn.className = 'px-4 py-2 rounded-xl bg-gold-500 hover:bg-gold-400 text-navy-bg font-extrabold text-xs sm:text-sm flex items-center gap-1.5 cursor-pointer shrink-0';
      }
    }

    // =========================================================================
    // تصدير واستيراد ودمج JSON (مع رفع المدمج للسحابة تلقائياً)
    // =========================================================================
    function exportJSON() {
      const blob = new Blob([JSON.stringify(students, null, 2)], { type: 'application/json;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `بيانات_فرسان_الفجر_${getTodayKey()}.json`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('تم تصدير ملف البيانات بنجاح.', 'success');
    }

    function importJSON(ev) {
      const file = ev.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const data = JSON.parse(e.target.result);
          const list = Array.isArray(data) ? data : (data && Array.isArray(data.students) ? data.students : null);
          if (!list) return showToast('ملف JSON غير صالح.', 'error');

          const map = new Map(students.map(s => [s.id, s]));
          const changed = [];
          list.forEach(item => {
            const norm = normalizeStudent(item);
            if (!norm) return;
            if (map.has(norm.id)) {
              const cur = map.get(norm.id);
              cur.attendanceDates = Array.from(new Set([...cur.attendanceDates, ...norm.attendanceDates])).sort();
              cur.name = norm.name;
              changed.push(cur);
            } else {
              map.set(norm.id, norm);
              changed.push(norm);
            }
          });
          students = Array.from(map.values());
          saveData();
          if (window.FajrCloud && changed.length) {
            window.FajrCloud.upsertManyStudents(changed);
          }
          renderAll();
          showToast('تم استيراد ودمج البيانات ومزامنتها سحابياً.', 'success');
        } catch {
          showToast('تعذر قراءة ملف JSON.', 'error');
        } finally {
          ev.target.value = '';
        }
      };
      reader.readAsText(file, 'utf-8');
    }

    // =========================================================================
    // العرض والواجهة
    // =========================================================================
    function escapeHtml(s) {
      return String(s || '').replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
    }

    function renderAll() {
      const todayKey = getTodayKey();
      const activeKey = selectedDayKey || todayKey;

      document.getElementById('headerDateText').textContent = formatHeaderArabic(todayKey);
      document.getElementById('navCountBadge').textContent = students.length;

      const activePresentCount = students.filter(s => s.attendanceDates.includes(activeKey)).length;
      document.getElementById('headerTodayCount').textContent = activePresentCount;
      document.getElementById('statTotal').textContent = students.length;
      document.getElementById('statPresent').textContent = activePresentCount;

      renderDaysStrip(activeKey);
      renderStudents(activeKey);
      renderScanLog(activeKey);
    }

    function renderDaysStrip(activeKey) {
      const days = buildDaysArray();
      const container = document.getElementById('daysContainer');
      const banner = document.getElementById('activeDayBannerText');
      banner.textContent = `اليوم المحدد للتسجيل: ${getArabicDayName(activeKey)} (${formatShortDate(activeKey)})`;

      container.innerHTML = days.map(d => {
        const isSel = d.key === activeKey;
        const count = students.filter(s => s.attendanceDates.includes(d.key)).length;
        const baseCls = isSel
          ? 'bg-gold-500/20 border-gold-400 text-white ring-2 ring-gold-400'
          : 'bg-navy-deep border-navy-border text-slate-300 hover:border-gold-500/50';
        return `
          <button
            type="button"
            onclick="selectDay('${d.key}')"
            class="shrink-0 w-28 p-2.5 rounded-xl border text-right cursor-pointer flex flex-col gap-1 ${baseCls}"
          >
            <div class="flex items-center justify-between gap-1">
              <span class="text-[10px] font-bold text-slate-400">يوم ${d.dayNum}</span>
              ${d.isToday ? '<span class="text-[10px] font-black px-1.5 py-0.5 rounded bg-gold-500 text-navy-bg">اليوم</span>' : '<span class="text-[10px] font-bold text-slate-400">مفتوح</span>'}
            </div>
            <div class="text-xs font-extrabold truncate">${escapeHtml(d.dayName)}</div>
            <div class="text-[11px] font-mono opacity-80">${d.shortDate}</div>
            <div class="text-[10px] font-bold text-emerald-400">حضور: ${count}</div>
          </button>
        `;
      }).join('');
    }

    function renderStudents(activeKey) {
      const key = activeKey || selectedDayKey || getTodayKey();
      const q = (document.getElementById('searchInput')?.value || '').trim().toLowerCase();
      const list = students.filter(s => !q || s.name.toLowerCase().includes(q) || s.id.toLowerCase().includes(q));
      const box = document.getElementById('studentsList');

      if (!list.length) {
        box.innerHTML = `
          <div class="app-card rounded-2xl p-8 text-center space-y-1">
            <div class="text-base font-extrabold text-white">لا يوجد طلاب لعرضهم</div>
            <p class="text-xs text-slate-400">انتقل إلى خانة "إضافة طالب" لتسجيل الطلاب وإصدار بطاقاتهم</p>
          </div>
        `;
        return;
      }

      box.innerHTML = list.map(st => {
        const present = st.attendanceDates.includes(key);
        return `
          <div class="app-card rounded-2xl p-4 flex flex-wrap items-center justify-between gap-3">
            <div class="min-w-0">
              <div class="text-sm sm:text-base font-extrabold text-white truncate">${escapeHtml(st.name)}</div>
              <div class="flex flex-wrap items-center gap-2 mt-1">
                <span class="text-[11px] font-bold text-gold-400 bg-gold-500/10 border border-gold-500/20 px-2 py-0.5 rounded-md">
                  إجمالي الأيام: ${st.attendanceDates.length}
                </span>
                <span class="text-[10px] font-mono text-slate-400">${escapeHtml(st.id.slice(0, 14))}...</span>
              </div>
            </div>

            <div class="flex flex-wrap items-center gap-2">
              <button
                type="button"
                onclick="toggleAttendance('${escapeHtml(st.id)}')"
                class="px-3.5 py-2 rounded-xl text-xs font-extrabold cursor-pointer ${
                  present
                    ? 'bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/40 text-emerald-300'
                    : 'bg-gold-500 hover:bg-gold-400 text-navy-bg font-black'
                }"
              >
                ${present ? 'مسجل ✓' : 'تسجيل حضور'}
              </button>
              <button
                type="button"
                onclick="openCardModal('${escapeHtml(st.id)}')"
                class="px-3 py-2 rounded-xl bg-navy-deep hover:bg-navy-cardHover border border-navy-border text-gold-400 text-xs font-bold cursor-pointer"
              >
                الباركود
              </button>
              <button
                type="button"
                onclick="askDeleteStudent('${escapeHtml(st.id)}')"
                class="p-2 rounded-xl bg-rose-950/50 hover:bg-rose-900/70 border border-rose-800/40 text-rose-300 cursor-pointer"
                title="حذف"
              >
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
                </svg>
              </button>
            </div>
          </div>
        `;
      }).join('');
    }

    function renderScanLog(activeKey) {
      document.getElementById('scanDayLabel').textContent =
        `اليوم المحدد: ${getArabicDayName(activeKey)} (${formatShortDate(activeKey)}) — يتم التسجيل في هذا اليوم`;

      const presentList = students.filter(s => s.attendanceDates.includes(activeKey));
      document.getElementById('scanLogBadge').textContent = `${presentList.length} طلاب`;
      const logBox = document.getElementById('scanLogList');

      if (!presentList.length) {
        logBox.innerHTML = `<div class="text-center py-6 text-xs sm:text-sm text-slate-400">لم يتم تسجيل حضور أي طالب في هذا اليوم بعد</div>`;
        return;
      }

      logBox.innerHTML = presentList.map(st => `
        <div class="flex items-center justify-between gap-2 p-3 rounded-xl bg-navy-deep border border-navy-border">
          <div class="flex items-center gap-2.5 min-w-0">
            <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shrink-0"></span>
            <span class="text-sm font-bold text-white truncate">${escapeHtml(st.name)}</span>
          </div>
          <span class="text-[11px] font-bold text-emerald-300 bg-emerald-500/15 border border-emerald-500/30 px-2.5 py-1 rounded-lg shrink-0">
            حاضر ✓
          </span>
        </div>
      `).join('');
    }

    // =========================================================================
    // الساعة الحية وتبديل اليوم تلقائياً عند الساعة 12 منتصف الليل
    // =========================================================================
    function tickClock() {
      const now = new Date();
      const clock = document.getElementById('liveClock');
      if (clock) {
        clock.textContent =
          String(now.getHours()).padStart(2, '0') + ':' +
          String(now.getMinutes()).padStart(2, '0') + ':' +
          String(now.getSeconds()).padStart(2, '0');
      }
      const curKey = dateToKey(now);
      if (trackedTodayKey && curKey !== trackedTodayKey) {
        trackedTodayKey = curKey;
        selectedDayKey = curKey;
        renderAll();
        showToast(`بدأ يوم جديد تلقائياً: ${formatHeaderArabic(curKey)}`, 'info');
      }
    }

    window.addEventListener('DOMContentLoaded', () => {
      loadInitialData();
      tickClock();
      setInterval(tickClock, 1000);
    });
  </script>

  <!-- ربط Firebase Realtime Database للمزامنة اللحظية بين كل الأجهزة -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
    import { getDatabase, ref, set, update, remove, onValue } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

    const firebaseConfig = {
      apiKey: "AIzaSyBF9rxncKCZLmwEvshKsxCC2GF9c_mvlFg",
      authDomain: "hasan-84bbd.firebaseapp.com",
      databaseURL: "https://hasan-84bbd-default-rtdb.firebaseio.com",
      projectId: "hasan-84bbd",
      storageBucket: "hasan-84bbd.firebasestorage.app",
      messagingSenderId: "709627055927",
      appId: "1:709627055927:web:ec1907ee9470134eae54b2"
    };

    const app = initializeApp(firebaseConfig);
    const db = getDatabase(app);

    const studentsRef = ref(db, "fajr_knights/students");
    const settingsRef = ref(db, "fajr_knights/settings");
    let firstSyncDone = false;
    let initialized = false;

    function handleSyncError(err) {
      setSyncStatus("error", "تعذر الاتصال السحابي");
      console.error("Firebase sync error:", err);
    }

    window.FajrCloud = {
      init() {
        if (initialized) return;
        initialized = true;
        setSyncStatus("connecting", "جاري الربط...");

        onValue(studentsRef, (snapshot) => {
          const val = snapshot.val();
          setSyncStatus("online", "متصل سحابياً");

          // في أول اتصال فقط: إذا كانت السحابة فارغة وعندك طلاب محفوظين محلياً، ارفعهم تلقائياً
          if (!firstSyncDone) {
            firstSyncDone = true;
            if (!val && Array.isArray(students) && students.length > 0) {
              const patch = {};
              students.forEach((st) => { patch[st.id] = studentToCloud(st); });
              update(studentsRef, patch).catch(handleSyncError);
              showToast("تم رفع طلابك المحليين إلى السحابة لمشاركتهم مع الجميع!", "success");
              return;
            }
          }

          applyCloudStudents(val);
        }, handleSyncError);

        onValue(settingsRef, (snapshot) => {
          const val = snapshot.val();
          if (val) {
            applyCloudSettings(val);
          } else if (settings && settings.startDate) {
            set(settingsRef, settings).catch(() => {});
          }
        }, () => {});
      },

      upsertStudent(student) {
        set(ref(db, "fajr_knights/students/" + student.id), studentToCloud(student))
          .catch(handleSyncError);
      },

      upsertManyStudents(list) {
        const patch = {};
        list.forEach((st) => { patch[st.id] = studentToCloud(st); });
        update(studentsRef, patch).catch(handleSyncError);
      },

      setAttendance(studentId, dayKey, isPresent) {
        const cellRef = ref(db, "fajr_knights/students/" + studentId + "/attendance/" + dayKey);
        const op = isPresent ? set(cellRef, true) : remove(cellRef);
        op.catch(handleSyncError);
      },

      deleteStudent(studentId) {
        remove(ref(db, "fajr_knights/students/" + studentId))
          .catch(handleSyncError);
      },

      saveSettings(cfg) {
        set(settingsRef, {
          contestDays: Number(cfg.contestDays) || 30,
          startDate: cfg.startDate || getTodayKey()
        }).catch(handleSyncError);
      }
    };

    // إذا تم تحميل الصفحة بالفعل قبل اكتمال تحميل الموديول، ابدأ الربط فوراً
    if (document.readyState === "complete" || document.readyState === "interactive") {
      if (typeof trackedTodayKey === "string" && trackedTodayKey) {
        window.FajrCloud.init();
      }
    }
  </script>
</body>
</html>
