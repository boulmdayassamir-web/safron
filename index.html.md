<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>زعفران إيراني فاخر - الريحان (0.5 غ)</title>  
    <!-- تحميل خط Cairo الأنيق من Google Fonts -->  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800;900&display=swap" rel="stylesheet">  
    <!-- تحميل Tailwind CSS -->  
    <script src="https://cdn.tailwindcss.com"></script>  
    <script>  
        tailwind.config = {  
            theme: {  
                extend: {  
                    fontFamily: {  
                        cairo: ['Cairo', 'sans-serif'],  
                    },  
                    colors: {  
                        saffron: {  
                            crimson: '#6B0F1A',   // عنابي داكن / أحمر قاني فاخر  
                            dark: '#4A0810',      // عنابي أعمق للتفاصيل  
                            red: '#9B1C2E',       // أحمر زعفراني  
                            gold: '#D4AF37',      // ذهبي كلاسيكي  
                            goldLight: '#F3E5AB', // ذهبي فاتح ناعم  
                            cream: '#FDFBF7',     // خلفية كريمية نظيفة  
                            sand: '#F5EFE6',      // بيج دافئ للأقسام الثانوية  
                        }  
                    },  
                    boxShadow: {  
                        'luxury': '0 20px 50px -12px rgba(107, 15, 26, 0.15)',  
                        'gold': '0 10px 25px -5px rgba(212, 175, 55, 0.35)',  
                    }  
                }  
            }  
        }  
    </script>  
    <style>  
        body {  
            font-family: 'Cairo', sans-serif;  
            background-color: #FDFBF7;  
            color: #2D1B1E;  
            scroll-behavior: smooth;  
        }  
        .gold-gradient {  
            background: linear-gradient(135deg, #D4AF37 0%, #F3E5AB 50%, #C59B27 100%);  
        }  
        .crimson-gradient {  
            background: linear-gradient(145deg, #6B0F1A 0%, #4A0810 100%);  
        }  
        .hero-pattern {  
            background-image: radial-gradient(rgba(212, 175, 55, 0.15) 1px, transparent 1px);  
            background-size: 24px 24px;  
        }  
        /* إخفاء أسهم حقل الأرقام الافتراضية */  
        input[type=number]::-webkit-inner-spin-button,  
        input[type=number]::-webkit-outer-spin-button {  
            -webkit-appearance: none;  
            margin: 0;  
        }  
        input[type=number] {  
            -moz-appearance: textfield;  
        }  
        /* حركة نبض خفيفة لزر الواتساب */  
        @keyframes softPulse {  
            0%, 100% { box-shadow: 0 0 0 0 rgba(37, 211, 102, 0.5); }  
            50% { box-shadow: 0 0 0 12px rgba(37, 211, 102, 0); }  
        }  
        .wa-pulse {  
            animation: softPulse 2.5s infinite;  
        }  
    </style>  
</head>  
<body class="bg-saffron-cream antialiased pb-24 md:pb-0">  
  
    <!-- شريط إعلاني علوي أنيق -->  
    <div class="crimson-gradient text-saffron-goldLight text-xs sm:text-sm py-2.5 px-4 text-center font-semibold tracking-wide">  
        ✨ زعفران إيراني أصلي درجة أولى — جودة مضمونة 100% | للطلب والاستفسار: <span dir="ltr" class="inline-block font-bold text-white">0795 22 43 93</span>  
    </div>  
  
    <!-- الهيدر (رأس الصفحة) -->  
    <header class="sticky top-0 z-40 bg-saffron-cream/90 backdrop-blur-md border-b border-saffron-gold/20">  
        <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 sm:h-20 flex items-center justify-between">  
            <!-- الشعار -->  
            <a href="#" class="flex items-center gap-2.5 group">  
                <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl crimson-gradient flex items-center justify-center shadow-md border border-saffron-gold/40 group-hover:scale-105 transition-transform">  
                    <!-- أيقونة زهرة الزعفران SVG -->  
                    <svg class="w-6 h-6 text-saffron-gold" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">  
                        <path d="M12 22v-8"/>  
                        <path d="M12 14c-3-1-5-4-5-8 3 0 5 2 5 8z"/>  
                        <path d="M12 14c3-1 5-4 5-8-3 0-5 2-5 8z"/>  
                        <path d="M12 14c0-4 0-7 0-11"/>  
                        <circle cx="12" cy="3" r="1" fill="currentColor"/>  
                    </svg>  
                </div>  
                <div>  
                    <h1 class="text-lg sm:text-xl font-black text-saffron-crimson leading-tight">الريحان</h1>  
                    <p class="text-[11px] sm:text-xs font-semibold text-saffron-gold -mt-0.5">للزعفران الإيراني الفاخر</p>  
                </div>  
            </a>  
  
            <!-- أزرار التنقل -->  
            <div class="flex items-center gap-3">  
                <a href="#features" class="hidden md:inline-block text-sm font-bold text-saffron-crimson/80 hover:text-saffron-crimson px-3 py-2 rounded-xl transition-colors">المميزات</a>  
                <a href="#order-section" class="bg-saffron-crimson hover:bg-saffron-dark text-white text-xs sm:text-sm font-bold px-4 sm:px-6 py-2.5 rounded-2xl shadow-md transition-all hover:shadow-lg flex items-center gap-2 border border-saffron-gold/30">  
                    <span>اطلب الآن</span>  
                    <span class="hidden sm:inline bg-saffron-gold/20 text-saffron-goldLight px-2 py-0.5 rounded-lg text-xs">1000 د.ج</span>  
                </a>  
            </div>  
        </div>  
    </header>  
  
    <!-- القسم الرئيسي (Hero Section) -->  
    <section class="relative overflow-hidden hero-pattern pt-8 pb-14 sm:py-16 lg:py-20">  
        <!-- تأثيرات إضاءة خلفية -->  
        <div class="absolute top-0 right-0 -mr-24 -mt-24 w-80 h-80 rounded-full bg-saffron-gold/15 blur-3xl pointer-events-none"></div>  
        <div class="absolute bottom-0 left-0 -ml-24 -mb-24 w-80 h-80 rounded-full bg-saffron-crimson/10 blur-3xl pointer-events-none"></div>  
  
        <div class="max-w-6xl mx-auto px-4 sm:px-6 relative z-10">  
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-10 lg:gap-14 items-center">  
  
                <!-- النصوص والتفاصيل -->  
                <div class="text-center lg:text-right order-2 lg:order-1">  
                    <div class="inline-flex items-center gap-2 bg-white border border-saffron-gold/40 rounded-full px-4 py-1.5 mb-5 shadow-sm">  
                        <span class="w-2 h-2 rounded-full bg-saffron-red animate-pulse"></span>  
                        <span class="text-xs sm:text-sm font-bold text-saffron-crimson">منتج أصلي 100% — نخب أول</span>  
                    </div>  
  
                    <h2 class="text-3xl sm:text-4xl lg:text-5xl font-black text-saffron-crimson leading-[1.25] mb-4">  
                        زعفران إيراني فاخر  
                        <span class="block text-transparent bg-clip-text bg-gradient-to-l from-saffron-red via-saffron-crimson to-amber-700 mt-1">  
                            « الريحان »  
                        </span>  
                    </h2>  
  
                    <p class="text-base sm:text-lg text-gray-700 leading-relaxed mb-7 max-w-xl mx-auto lg:mx-0">  
                        اكتشف روعة المذاق الأصيل والرائحة العطرية النفاذة. خيوط زعفران حمراء نقية منتقاة بعناية لتمنح أطباقك ومشروباتك لوناً ذهبياً ساحراً وجودة لا تضاهى.  
                    </p>  
  
                    <!-- بطاقة السعر والوزن البارزة -->  
                    <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 mb-8">  
                        <div class="bg-white border-2 border-saffron-gold/50 rounded-3xl px-6 py-4 shadow-luxury flex items-center gap-5">  
                            <div class="text-right">  
                                <span class="block text-xs font-bold text-gray-500">السعر للعلبة</span>  
                                <div class="flex items-baseline gap-1.5">  
                                    <span class="text-3xl sm:text-4xl font-black text-saffron-crimson">1000</span>  
                                    <span class="text-lg font-extrabold text-amber-700">د.ج</span>  
                                </div>  
                            </div>  
                            <div class="h-10 w-px bg-saffron-gold/30"></div>  
                            <div class="text-right">  
                                <span class="block text-xs font-bold text-gray-500">الوزن الصافي</span>  
                                <span class="text-xl font-black text-saffron-crimson" dir="ltr">0.5 g</span>  
                            </div>  
                        </div>  
                    </div>  
  
                    <!-- أزرار الإجراء -->  
                    <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-3.5">  
                        <a href="https://wa.me/213795224393?text=%D8%A7%D9%84%D8%B3%D9%84%D8%A7%D9%85%20%D8%B9%D9%84%D9%8A%D9%83%D9%85%D8%8C%20%D8%A3%D8%B1%D9%8A%D8%AF%20%D8%B7%D9%84%D8%A8%20%D8%B2%D8%B9%D9%81%D8%B1%D8%A7%D9%86%20%D8%A5%D9%8A%D8%B1%D8%A7%D9%86%D9%8A%20%D9%81%D8%A7%D8%AE%D8%B1%20-%20%D8%A7%D9%84%D8%B1%D9%8A%D8%AD%D8%A7%D9%86%20(0.5%20%D8%BA)%20%D8%A8%D8%B3%D8%B9%D8%B1%201000%20%D8%AF.%D8%AC"  
                           target="_blank"  
                           rel="noopener noreferrer"  
                           class="w-full sm:w-auto wa-pulse bg-[#25D366] hover:bg-[#1FB858] text-white font-extrabold text-base sm:text-lg px-8 py-4 rounded-2xl shadow-lg transition-all transform hover:-translate-y-0.5 flex items-center justify-center gap-3">  
                            <!-- أيقونة واتساب -->  
                            <svg class="w-6 h-6 fill-current" viewBox="0 0 24 24">  
                                <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>  
                            </svg>  
                            <span>اطلب الآن عبر واتساب</span>  
                        </a>  
                        <a href="#order-section" class="w-full sm:w-auto bg-white hover:bg-saffron-sand text-saffron-crimson font-bold text-base px-6 py-4 rounded-2xl border border-saffron-crimson/20 transition-all text-center">  
                            احسب الكمية واطلب  
                        </a>  
                    </div>  
                </div>  
  
                <!-- العرض البصري الفاخر للمنتج -->  
                <div class="order-1 lg:order-2 flex justify-center">  
                    <div class="relative w-72 h-72 sm:w-96 sm:h-96">  
                        <!-- هالة ذهبية خلفية -->  
                        <div class="absolute inset-0 rounded-[3rem] gold-gradient opacity-20 blur-xl transform rotate-6"></div>  
                        <!-- الإطار الرئيسي -->  
                        <div class="relative w-full h-full rounded-[2.5rem] crimson-gradient p-6 sm:p-8 shadow-luxury border-2 border-saffron-gold/40 flex flex-col items-center justify-center text-center overflow-hidden">  
                            <!-- زخرفة دائرية داخلية -->  
                            <div class="w-48 h-48 sm:w-64 sm:h-64 rounded-full bg-white/95 shadow-2xl border-4 border-saffron-gold flex flex-col items-center justify-center p-5 relative">  
                                <div class="absolute inset-2 rounded-full border border-dashed border-saffron-crimson/30"></div>  
                                <span class="text-xs sm:text-sm font-bold text-saffron-red tracking-wider mb-1">زعفران إيراني</span>  
                                <span class="text-lg sm:text-2xl font-black text-saffron-crimson">فاخر</span>  
                                <!-- رسم توضيحي لخيوط الزعفران الحمراء -->  
                                <svg class="w-16 h-12 sm:w-20 sm:h-14 my-1.5" viewBox="0 0 100 60" fill="none">  
                                    <path d="M25 50 C 30 30, 20 18, 15 10" stroke="#9B1C2E" stroke-width="3" stroke-linecap="round"/>  
                                    <path d="M40 52 C 42 30, 35 16, 30 6" stroke="#B91C1C" stroke-width="3.5" stroke-linecap="round"/>  
                                    <path d="M50 53 C 50 32, 52 15, 50 5" stroke="#6B0F1A" stroke-width="3.5" stroke-linecap="round"/>  
                                    <path d="M60 52 C 58 30, 65 16, 70 8" stroke="#9B1C2E" stroke-width="3.5" stroke-linecap="round"/>  
                                    <path d="M75 50 C 70 32, 80 18, 86 12" stroke="#B91C1C" stroke-width="3" stroke-linecap="round"/>  
                                    <path d="M32 48 C 45 36, 55 36, 68 48" stroke="#D4AF37" stroke-width="2" stroke-linecap="round" opacity="0.8"/>  
                                </svg>  
                                <div class="text-xl sm:text-2xl font-black text-gray-900" dir="ltr">0.5 غ</div>  
                                <div class="text-lg sm:text-xl font-black text-saffron-crimson mt-0.5">الريحان</div>  
                            </div>  
                            <!-- شارة السعر العائمة -->  
                            <div class="absolute bottom-4 left-4 bg-saffron-gold text-saffron-dark font-black text-sm sm:text-base px-4 py-1.5 rounded-full shadow-lg">  
                                1000 د.ج فقط  
                            </div>  
                        </div>  
                    </div>  
                </div>  
  
            </div>  
        </div>  
    </section>  
  
    <!-- قسم مميزات المنتج -->  
    <section id="features" class="py-14 sm:py-20 bg-saffron-sand/70 border-y border-saffron-gold/20">  
        <div class="max-w-6xl mx-auto px-4 sm:px-6">  
            <div class="text-center max-w-2xl mx-auto mb-12">  
                <span class="text-xs sm:text-sm font-extrabold text-amber-700 bg-saffron-goldLight/60 px-4 py-1 rounded-full">لماذا زعفران الريحان؟</span>  
                <h3 class="text-2xl sm:text-3xl font-black text-saffron-crimson mt-3">جودة استثنائية تليق بمطبخك</h3>  
            </div>  
  
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">  
                <!-- ميزة 1 -->  
                <div class="bg-white p-6 rounded-3xl shadow-sm border border-saffron-gold/20 hover:border-saffron-gold hover:shadow-luxury transition-all text-center group">  
                    <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-saffron-crimson/10 text-saffron-crimson flex items-center justify-center group-hover:scale-110 transition-transform">  
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"/>  
                        </svg>  
                    </div>  
                    <h4 class="text-lg font-black text-saffron-crimson mb-2">أصلي 100%</h4>  
                    <p class="text-sm text-gray-600 leading-relaxed">زعفران إيراني نقي خالٍ من أي إضافات أو ألوان صناعية.</p>  
                </div>  
  
                <!-- ميزة 2 -->  
                <div class="bg-white p-6 rounded-3xl shadow-sm border border-saffron-gold/20 hover:border-saffron-gold hover:shadow-luxury transition-all text-center group">  
                    <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-saffron-gold/20 text-amber-700 flex items-center justify-center group-hover:scale-110 transition-transform">  
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"/>  
                        </svg>  
                    </div>  
                    <h4 class="text-lg font-black text-saffron-crimson mb-2">لون ورائحة قوية</h4>  
                    <p class="text-sm text-gray-600 leading-relaxed">خيوط حمراء غنية تعطي لوناً ذهبياً ساحراً وعبقاً فواحاً بكمية قليلة.</p>  
                </div>  
  
                <!-- ميزة 3 -->  
                <div class="bg-white p-6 rounded-3xl shadow-sm border border-saffron-gold/20 hover:border-saffron-gold hover:shadow-luxury transition-all text-center group">  
                    <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-saffron-crimson/10 text-saffron-crimson flex items-center justify-center group-hover:scale-110 transition-transform">  
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" d="M3 6l3 1m0 0l-3 9a5.002 5.002 0 006.001 0M6 7l3 9M6 7l6-2m6 2l3-1m-3 1l-3 9a5.002 5.002 0 006.001 0M18 7l3 9m-3-9l-6-2m0-2v2m0 16V5m0 16H9m3 0h3"/>  
                        </svg>  
                    </div>  
                    <h4 class="text-lg font-black text-saffron-crimson mb-2">وزن صافي 0.5 غ</h4>  
                    <p class="text-sm text-gray-600 leading-relaxed">وزن دقيق مثالي للاستخدام المنزلي، الحلويات، والأطباق الفاخرة.</p>  
                </div>  
  
                <!-- ميزة 4 -->  
                <div class="bg-white p-6 rounded-3xl shadow-sm border border-saffron-gold/20 hover:border-saffron-gold hover:shadow-luxury transition-all text-center group">  
                    <div class="w-14 h-14 mx-auto mb-4 rounded-2xl bg-saffron-gold/20 text-amber-700 flex items-center justify-center group-hover:scale-110 transition-transform">  
                        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
                            <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>  
                        </svg>  
                    </div>  
                    <h4 class="text-lg font-black text-saffron-crimson mb-2">تعبئة محكمة</h4>  
                    <p class="text-sm text-gray-600 leading-relaxed">علبة عملية محكمة الإغلاق تحفظ الزعفران من الرطوبة وتبقي رائحته طازجة.</p>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <!-- قسم حاسبة الكمية والطلب عبر واتساب -->  
    <section id="order-section" class="py-16 sm:py-24 px-4 sm:px-6">  
        <div class="max-w-3xl mx-auto">  
            <div class="bg-white rounded-[2.5rem] shadow-luxury border-2 border-saffron-gold/30 overflow-hidden">  
                <!-- رأس البطاقة -->  
                <div class="crimson-gradient p-6 sm:p-8 text-center text-white">  
                    <h3 class="text-2xl sm:text-3xl font-black mb-2">اطلب زعفران الريحان الآن</h3>  
                    <p class="text-saffron-goldLight text-sm sm:text-base">اختر الكمية المناسبة لك وسيتم تجهيز رسالة الطلب تلقائياً عبر واتساب</p>  
                </div>  
  
                <!-- جسم النموذج -->  
                <div class="p-6 sm:p-10 space-y-6">  
                    <!-- اختيار الكمية -->  
                    <div class="bg-saffron-cream p-5 rounded-3xl border border-saffron-gold/30 flex flex-col sm:flex-row items-center justify-between gap-4">  
                        <div class="text-center sm:text-right">  
                            <span class="block text-sm font-bold text-gray-500">الكمية المطلوبة (عدد العلب)</span>  
                            <span class="text-base font-black text-saffron-crimson">زعفران الريحان 0.5 غ (1000 د.ج / علبة)</span>  
                        </div>  
  
                        <div class="flex items-center gap-3 bg-white p-1.5 rounded-2xl border border-saffron-gold/40 shadow-sm">  
                            <button type="button" id="decreaseBtn" aria-label="إنقاص الكمية" class="w-11 h-11 rounded-xl bg-saffron-sand hover:bg-saffron-gold/30 text-saffron-crimson font-black text-xl flex items-center justify-center transition-colors">  
                                −  
                            </button>  
                            <input type="number" id="quantityInput" value="1" min="1" max="100" readonly class="w-14 text-center text-2xl font-black text-saffron-crimson bg-transparent focus:outline-none">  
                            <button type="button" id="increaseBtn" aria-label="زيادة الكمية" class="w-11 h-11 rounded-xl bg-saffron-crimson hover:bg-saffron-dark text-white font-black text-xl flex items-center justify-center transition-colors">  
                                +  
                            </button>  
                        </div>  
                    </div>  
  
                    <!-- ملخص السعر الإجمالي -->  
                    <div class="flex items-center justify-between px-5 py-4 rounded-2xl bg-saffron-goldLight/30 border border-saffron-gold/40">  
                        <div>  
                            <span class="block text-sm font-bold text-gray-700">السعر الإجمالي</span>  
                            <span id="calcFormula" class="text-xs font-semibold text-gray-500">1 × 1000 د.ج</span>  
                        </div>  
                        <div class="flex items-baseline gap-1.5">  
                            <span id="totalPrice" class="text-3xl sm:text-4xl font-black text-saffron-crimson">1000</span>  
                            <span class="text-lg font-extrabold text-amber-800">د.ج</span>  
                        </div>  
                    </div>  
  
                    <!-- حقول اختيارية: الاسم والولاية -->  
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">  
                        <div>  
                            <label for="customerName" class="block text-sm font-bold text-saffron-crimson mb-2">الاسم الكامل <span class="text-gray-400 font-normal">(اختياري)</span></label>  
                            <input type="text" id="customerName" placeholder="مثال: محمد بن علي" class="w-full px-4 py-3.5 rounded-2xl bg-saffron-cream border border-gray-200 focus:border-saffron-gold focus:ring-2 focus:ring-saffron-gold/20 outline-none transition-all text-sm sm:text-base">  
                        </div>  
                        <div>  
                            <label for="customerState" class="block text-sm font-bold text-saffron-crimson mb-2">الولاية / البلدية <span class="text-gray-400 font-normal">(اختياري)</span></label>  
                            <input type="text" id="customerState" placeholder="مثال: ميلة - شلغوم العيد" class="w-full px-4 py-3.5 rounded-2xl bg-saffron-cream border border-gray-200 focus:border-saffron-gold focus:ring-2 focus:ring-saffron-gold/20 outline-none transition-all text-sm sm:text-base">  
                        </div>  
                    </div>  
  
                    <!-- زر إتمام الطلب عبر واتساب -->  
                    <button type="button" id="submitOrderBtn" class="w-full bg-[#25D366] hover:bg-[#1FB858] text-white font-black text-lg sm:text-xl py-4 px-6 rounded-2xl shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5 flex items-center justify-center gap-3">  
                        <svg class="w-7 h-7 fill-current" viewBox="0 0 24 24">  
                            <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>  
                        </svg>  
                        <span>إتمام الطلب عبر واتساب</span>  
                    </button>  
  
                    <p class="text-center text-xs text-gray-500">  
                        بالضغط على الزر، سيتم توجيهك مباشرة إلى محادثة واتساب على الرقم <span dir="ltr" class="font-bold text-saffron-crimson">0795 22 43 93</span> لتأكيد طلبك.  
                    </p>  
                </div>  
            </div>  
        </div>  
    </section>  
  
    <!-- الفوتر (تذييل الصفحة) -->  
    <footer class="bg-saffron-dark text-saffron-goldLight py-10 px-4 text-center">  
        <div class="max-w-4xl mx-auto space-y-3">  
            <h4 class="text-xl font-black text-white">زعفران إيراني فاخر — الريحان</h4>  
            <p class="text-sm opacity-80">أصالة المذاق وجودة النخب الأول في كل علبة</p>  
            <div class="pt-2">  
                <a href="tel:0795224393" class="inline-flex items-center gap-2 bg-white/10 hover:bg-white/20 text-white px-5 py-2 rounded-full text-sm font-bold transition-colors" dir="ltr">  
                    <span>📞</span> 0795 22 43 93  
                </a>  
            </div>  
            <p class="text-xs opacity-60 pt-4">© 2026 الريحان للزعفران الإيراني الفاخر. جميع الحقوق محفوظة.</p>  
        </div>  
    </footer>  
  
    <!-- شريط سفلي ثابت للهواتف الذكية فقط -->  
    <div class="fixed bottom-0 inset-x-0 z-50 md:hidden bg-white/95 backdrop-blur-md border-t border-saffron-gold/40 shadow-[0_-10px_25px_rgba(0,0,0,0.08)] px-4 py-3">  
        <div class="flex items-center justify-between gap-3">  
            <div>  
                <span class="block text-[11px] font-bold text-gray-500">الإجمالي (<span id="stickyQty">1</span> علبة)</span>  
                <span class="text-xl font-black text-saffron-crimson"><span id="stickyPrice">1000</span> <small class="text-xs font-extrabold text-amber-700">د.ج</small></span>  
            </div>  
            <button type="button" id="stickyOrderBtn" class="flex-1 max-w-[210px] bg-[#25D366] active:bg-[#1FB858] text-white font-extrabold text-sm py-3 px-4 rounded-xl shadow-md flex items-center justify-center gap-2">  
                <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">  
                    <path d="M12.031 6.172c-3.181 0-5.767 2.586-5.768 5.766-.001 1.298.38 2.27 1.019 3.287l-.582 2.128 2.182-.573c.978.58 1.911.928 3.145.929 3.178 0 5.767-2.587 5.768-5.766.001-3.187-2.575-5.77-5.764-5.771zm3.392 8.244c-.144.405-.837.774-1.17.824-.299.045-.677.063-1.092-.069-.252-.08-.575-.187-.988-.365-1.739-.751-2.874-2.502-2.961-2.617-.087-.116-.708-.94-.708-1.793s.448-1.273.607-1.446c.159-.173.346-.217.462-.217l.332.006c.106.005.249-.04.39.298.144.347.491 1.2.534 1.287.043.087.072.188.014.304-.058.116-.087.188-.173.289l-.26.304c-.087.086-.177.18-.076.354.101.174.449.741.964 1.201.662.591 1.221.774 1.394.86s.274.072.376-.043c.101-.116.433-.506.549-.68.116-.173.231-.145.39-.087s1.011.477 1.184.564.289.13.332.202c.045.072.045.419-.1.824zm-3.423-14.416c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm.029 18.88c-1.161 0-2.305-.292-3.318-.844l-3.677.964.984-3.595c-.607-1.052-.927-2.246-.926-3.468.001-3.825 3.113-6.937 6.937-6.937 1.856.001 3.598.723 4.907 2.034 1.31 1.311 2.031 3.054 2.03 4.908-.001 3.825-3.113 6.938-6.937 6.938z"/>  
                </svg>  
                <span>اطلب عبر واتساب</span>  
            </button>  
        </div>  
    </div>  
  
    <!-- كود JavaScript التفاعلي -->  
    <script>  
        const UNIT_PRICE = 1000;  
        const WHATSAPP_NUMBER = '213795224393';  
  
        const quantityInput = document.getElementById('quantityInput');  
        const decreaseBtn = document.getElementById('decreaseBtn');  
        const increaseBtn = document.getElementById('increaseBtn');  
        const totalPriceEl = document.getElementById('totalPrice');  
        const calcFormulaEl = document.getElementById('calcFormula');  
        const stickyQtyEl = document.getElementById('stickyQty');  
        const stickyPriceEl = document.getElementById('stickyPrice');  
        const customerNameInput = document.getElementById('customerName');  
        const customerStateInput = document.getElementById('customerState');  
        const submitOrderBtn = document.getElementById('submitOrderBtn');  
        const stickyOrderBtn = document.getElementById('stickyOrderBtn');  
  
        // تحديث السعر الإجمالي في جميع العناصر  
        function updateTotal() {  
            let qty = parseInt(quantityInput.value, 10);  
            if (isNaN(qty) || qty < 1) {  
                qty = 1;  
                quantityInput.value = 1;  
            }  
            const total = qty * UNIT_PRICE;  
            totalPriceEl.textContent = total.toLocaleString('en-US');  
            calcFormulaEl.textContent = `${qty} × ${UNIT_PRICE} د.ج`;  
            stickyQtyEl.textContent = qty;  
            stickyPriceEl.textContent = total.toLocaleString('en-US');  
        }  
  
        // أزرار الزيادة والنقصان  
        decreaseBtn.addEventListener('click', () => {  
            const current = parseInt(quantityInput.value, 10) || 1;  
            if (current > 1) {  
                quantityInput.value = current - 1;  
                updateTotal();  
            }  
        });  
  
        increaseBtn.addEventListener('click', () => {  
            const current = parseInt(quantityInput.value, 10) || 1;  
            if (current < 100) {  
                quantityInput.value = current + 1;  
                updateTotal();  
            }  
        });  
  
        // إنشاء رابط واتساب وفتحه برسالة جاهزة ومنسقة  
        function sendWhatsAppOrder() {  
            const qty = parseInt(quantityInput.value, 10) || 1;  
            const total = qty * UNIT_PRICE;  
            const name = customerNameInput.value.trim();  
            const state = customerStateInput.value.trim();  
  
            let message = `السلام عليكم، أريد طلب:\n`;  
            message += `🌸 المنتج: زعفران إيراني فاخر - الريحان (0.5 غ)\n`;  
            message += `📦 الكمية: ${qty} علبة\n`;  
            message += `💰 السعر الإجمالي: ${total} د.ج\n`;  
  
            if (name) {  
                message += `👤 الاسم: ${name}\n`;  
            }  
            if (state) {  
                message += `📍 الولاية: ${state}\n`;  
            }  
  
            message += `\nأرجو تأكيد الطلب وتوضيح طريقة الاستلام. شكراً!`;  
  
            const url = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(message)}`;  
            window.open(url, '_blank', 'noopener,noreferrer');  
        }  
  
        submitOrderBtn.addEventListener('click', sendWhatsAppOrder);  
        stickyOrderBtn.addEventListener('click', sendWhatsAppOrder);  
  
        // تهيئة أولية  
        updateTotal();  
    </script>  
</body>  
</html>  
