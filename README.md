<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="google-site-verification" content="Sgj3Xqlne4EQGNeRzE6KsuPV5DbZG_or-_QVvP_8DU0" />
<title>روان‌سنج | آزمون‌های آنلاین روانشناسی و شخصیت</title>
<meta name="description" content="سامانه روان‌سنج؛ جستجو و انجام آزمون‌های آنلاین روانشناسی، شخصیت، خودشناسی، سلامت روان و روابط.">
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
body{font-family:'Vazirmatn',sans-serif;-webkit-font-smoothing:antialiased}
@keyframes fadeIn{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}
@keyframes scaleIn{from{opacity:0;transform:scale(.95)}to{opacity:1;transform:scale(1)}}
@keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-6px)}}
@keyframes shimmer{0%{background-position:-200% 0}100%{background-position:200% 0}}
@keyframes unlock{0%{transform:scale(.6);opacity:0}60%{transform:scale(1.15)}100%{transform:scale(1);opacity:1}}
@keyframes pulse-dot{0%,100%{opacity:.4;transform:scale(.8)}50%{opacity:1;transform:scale(1)}}
.fade-in{animation:fadeIn .4s ease-out}
.scale-in{animation:scaleIn .3s ease-out}
.float{animation:float 3s ease-in-out infinite}
.unlock{animation:unlock .6s ease-out}
.gradient-text{background:linear-gradient(135deg,#3b82f6,#8b5cf6,#ec4899);-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent}
.card-hover{transition:all .35s cubic-bezier(.4,0,.2,1)}
.card-hover:hover{transform:translateY(-5px)}
.bar-fill{transition:width 1.2s cubic-bezier(.4,0,.2,1)}
.ring-progress{transform:rotate(-90deg);transform-origin:50% 50%}
.shimmer{background:linear-gradient(90deg,transparent,rgba(255,255,255,.3),transparent);background-size:200% 100%;animation:shimmer 2s infinite}
.pulse-dot{animation:pulse-dot 1.4s ease-in-out infinite}

.psy-hero{position:relative;overflow:hidden;border-radius:26px;padding:38px 28px;background:linear-gradient(125deg,#e0f2fe,#e0e7ff 55%,#ede9fe);border:1px solid #dbeafe;color:#172554}
.psy-hero-art{position:absolute;left:5%;top:5%;font-size:clamp(75px,15vw,160px);opacity:.12;transform:rotate(-15deg);pointer-events:none}
.psy-kicker{display:inline-block;background:#ffffffbb;border-radius:30px;padding:5px 14px;font-size:13px;font-weight:700;color:#4338ca}
.psy-hero h1{font-size:clamp(28px,5vw,48px);font-weight:800;margin:15px 0 8px;line-height:1.5}
.psy-hero p{color:#475569;max-width:620px;line-height:1.9}
.psy-search{display:flex;align-items:center;gap:12px;background:white;border:1px solid #cbd5e1;border-radius:16px;padding:12px 16px;margin-top:22px;max-width:680px;box-shadow:0 6px 20px #33415512}
.psy-search input{width:100%;outline:none;background:transparent;font:inherit;min-width:0}
.psy-section-head{display:flex;justify-content:space-between;align-items:center;gap:12px;margin-bottom:16px}
.psy-section-head h2{font-size:23px;font-weight:800;color:#1e293b}.psy-section-head p{font-size:13px;color:#64748b;margin-top:3px}
.psy-all{color:#4338ca;font-weight:700;font-size:13px;white-space:nowrap}
.psy-categories{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px}
.psy-category{background:white;border:1px solid #e2e8f0;border-radius:18px;padding:18px 8px;display:flex;flex-direction:column;align-items:center;gap:6px;box-shadow:0 3px 12px #33415508;transition:.2s}
.psy-category:hover,.psy-category.selected{border-color:#6366f1;transform:translateY(-2px)}
.psy-cat-icon{display:grid;place-items:center;width:52px;height:52px;border-radius:16px;font-size:27px}.psy-category strong{font-size:15px;color:#1e293b}.psy-category small{font-size:12px;color:#64748b}
.psy-tests{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:16px}.psy-test{background:white;border:1px solid #e2e8f0;border-radius:20px;overflow:hidden;text-align:right;box-shadow:0 4px 16px #3341550b;display:flex;flex-direction:column}
.psy-test-top{display:flex;align-items:center;justify-content:space-between;padding:18px 20px}.psy-test-top span{font-size:38px}.psy-test-top small{background:#ffffffb8;border-radius:20px;padding:4px 10px;color:#334155}
.psy-test-body{padding:18px;display:flex;flex-direction:column;flex:1}.psy-test-body h3{font-size:18px;font-weight:800;color:#1e293b}.psy-test-body p{font-size:13px;color:#64748b;line-height:1.8;margin:8px 0 15px;flex:1}.psy-meta{display:flex;gap:14px;color:#64748b;font-size:12px;border-top:1px solid #e2e8f0;padding-top:12px}.psy-start{margin-top:12px;font-size:13px;font-weight:700;color:#4338ca}
.psy-note{margin-top:28px;padding:16px;background:#eef2ff;color:#3730a3;border-radius:16px;text-align:center;font-weight:600}.psy-disclaimer{text-align:center;color:#64748b;font-size:12px;margin-top:14px}
@media(max-width:700px){.psy-categories{grid-template-columns:repeat(2,minmax(0,1fr))}.psy-tests{grid-template-columns:repeat(2,minmax(0,1fr));gap:10px}.psy-hero{padding:25px 17px}.psy-test-body{padding:12px}.psy-test-top{padding:12px}.psy-meta{gap:5px;flex-wrap:wrap}.psy-test-body h3{font-size:15px}}
@media(max-width:380px){.psy-tests{grid-template-columns:1fr}}

</style>
</head>
<body class="bg-gradient-to-br from-slate-50 via-blue-50 to-purple-50 min-h-screen">
<header class="sticky top-0 z-50 backdrop-blur-md bg-white/80 border-b border-slate-200/60">
  <div class="max-w-6xl mx-auto px-4 h-16 flex items-center justify-between">
    <a href="#" onclick="go('home');return false" class="flex items-center gap-2 font-extrabold text-lg">
      <span class="text-2xl float">🧠</span>
      <span class="gradient-text">روان‌سنج</span>
    </a>
    <nav class="flex items-center gap-1 text-sm">
      <a href="#" onclick="go('home');return false" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition">خانه</a>
      <a href="#" onclick="go('about');return false" class="px-3 py-2 rounded-lg hover:bg-slate-100 transition">درباره ما</a>
    </nav>
  </div>
</header>
<main id="app" class="max-w-6xl mx-auto px-4 py-8"></main>

<script>
window._fb = null;
</script>

<script type="module">
import { initializeApp } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js';
import { getDatabase, ref, set, get, onValue, update, query, orderByChild } from 'https://www.gstatic.com/firebasejs/10.12.0/firebase-database.js';

// ═══════════════════════════════════════════════════════════
// 🔥 Firebase Config
// ═══════════════════════════════════════════════════════════
const FIREBASE_CONFIG = {
  apiKey: "AIzaSyB6GfLDiHzNHwSgE7dfvBK4nW3pC1ujqkI",
  authDomain: "psy-tests-46850.firebaseapp.com",
  databaseURL: "https://psy-tests-46850-default-rtdb.firebaseio.com",
  projectId: "psy-tests-46850",
  storageBucket: "psy-tests-46850.firebasestorage.app",
  messagingSenderId: "174899323177",
  appId: "1:174899323177:web:c6417b62e34321faadd738"
};

try {
  const app = initializeApp(FIREBASE_CONFIG);
  const db = getDatabase(app);
  window._fb = { set, get, onValue, update, query, orderByChild, db, ref };
  console.log('✅ Firebase connected');
} catch(e) {
  console.error('❌ Firebase init failed:', e);
}

if(window._bootApp) window._bootApp();
</script>

<script>
// ═══════════════════════════════════════════════════════════
// ⚙️ تنظیمات پرداخت
// ═══════════════════════════════════════════════════════════
const PAYMENT = {
  amount: 180000,
  amountText: '۱۸۰٬۰۰۰ تومان',
  cardNumber: '5859831028857414',
  cardHolder: 'میلاد امامی',
  bankName: 'بانک تجارت',
  whatsappNumber: '989160331311'
};

const ADMIN_PASSWORD = 'milad-1403';

const LIKERT=[
  {text:'کاملاً مخالفم',score:1},{text:'مخالفم',score:2},
  {text:'بی‌نظر',score:3},{text:'موافقم',score:4},{text:'کاملاً موافقم',score:5}
];
const W=qs=>qs.map(q=>({...q,options:LIKERT}));

const CATS={
  'شخصیت':{grad:'from-blue-500 to-indigo-600',light:'bg-blue-50',text:'text-blue-700',border:'border-blue-200'},
  'هیجانات':{grad:'from-purple-500 to-pink-600',light:'bg-purple-50',text:'text-purple-700',border:'border-purple-200'},
  'خودشناسی':{grad:'from-emerald-500 to-teal-600',light:'bg-emerald-50',text:'text-emerald-700',border:'border-emerald-200'},
  'سلامت روان':{grad:'from-rose-500 to-pink-600',light:'bg-rose-50',text:'text-rose-700',border:'border-rose-200'},
  'روابط':{grad:'from-pink-500 to-fuchsia-600',light:'bg-pink-50',text:'text-pink-700',border:'border-pink-200'},
  'شغل و حرفه':{grad:'from-amber-500 to-orange-600',light:'bg-amber-50',text:'text-amber-700',border:'border-amber-200'}
};

const TESTS=[
{id:'big-five',title:'شخصیت پنج‌عاملی (Big Five)',emoji:'🎭',description:'پنج بُعد اصلی شخصیت شما را می‌سنجد: برون‌گرایی، توافق‌پذیری، وجدان‌گرایی، روان‌رنجوری و تجربه‌پذیری.',category:'شخصیت',duration:5,
dimensions:[
{id:'extraversion',label:'برون‌گرایی',interpretations:[
{min:1,max:2.5,text:'شما بیشتر درون‌گرا هستید و از آرامش و تعامل‌های عمیق لذت می‌برید.',strengths:['تفکر عمیق','استقلال'],challenges:['ممکن است در جمع‌های بزرگ خسته شوید']},
{min:2.5,max:3.5,text:'شما تعادلی بین درون‌گرایی و برون‌گرایی دارید.',strengths:['انعطاف اجتماعی'],challenges:['گاهی در جمع‌ها دودل می‌شوید']},
{min:3.5,max:5,text:'شما برون‌گرا هستید و از تعامل با دیگران انرژی می‌گیرید.',strengths:['ارتباط آسان','انرژی اجتماعی'],challenges:['ممکن است نیاز به تنهایی را نادیده بگیرید']}]},
{id:'agreeableness',label:'توافق‌پذیری',interpretations:[
{min:1,max:2.5,text:'شما رقابتی و مستقیم هستید و قاطعانه از نظرتان دفاع می‌کنید.',strengths:['قاطعیت','تفکر نقاد'],challenges:['ممکن است در روابط تنش ایجاد شود']},
{min:2.5,max:3.5,text:'شما بین همکاری و استقلال رأی تعادل دارید.',strengths:['مذاکره‌گری','انصاف'],challenges:['گاهی در تصمیم‌ها دودل می‌شوید']},
{min:3.5,max:5,text:'شما همدل، مهربان و اهل همکاری هستید.',strengths:['همدلی','روابط گرم'],challenges:['ممکن است در «نه» گفتن مشکل داشته باشید']}]},
{id:'conscientiousness',label:'وجدان‌گرایی',interpretations:[
{min:1,max:2.5,text:'شما انعطاف‌پذیر و خودانگیخته هستید.',strengths:['خلاقیت','انعطاف'],challenges:['ممکن است در نظم و پیگیری دچار مشکل شوید']},
{min:2.5,max:3.5,text:'شما بین نظم و انعطاف تعادل دارید.',strengths:['تعادل','سازگاری'],challenges:['گاهی در اولویت‌بندی تردید می‌شوید']},
{min:3.5,max:5,text:'شما منظم، مسئولیت‌پذیر و هدف‌گرا هستید.',strengths:['نظم','پیگیری'],challenges:['ممکن است گاهی کمال‌گرا شوید']}]},
{id:'neuroticism',label:'روان‌رنجوری',interpretations:[
{min:1,max:2.5,text:'شما از نظر هیجانی باثبات هستید و در فشار آرامش خود را حفظ می‌کنید.',strengths:['آرامش','ثبات هیجانی'],challenges:['ممکن است هیجانات دیگران را کمتر درک کنید']},
{min:2.5,max:3.5,text:'شما در موقعیت‌های فشار معمولاً تعادل خود را حفظ می‌کنید.',strengths:['تعادل هیجانی'],challenges:['گاهی نگرانی‌های مقطعی دارید']},
{min:3.5,max:5,text:'شما حساسیت هیجانی بالایی دارید و ممکن است در فشار مضطرب شوید.',strengths:['حساسیت به محیط','هوشیاری'],challenges:['ممکن است نگرانی و اضطراب تجربه کنید']}]},
{id:'openness',label:'تجربه‌پذیری',interpretations:[
{min:1,max:2.5,text:'شما واقع‌گرا و عمل‌گرا هستید.',strengths:['عمل‌گرایی','ثبات'],challenges:['ممکن است از تجربه‌های جدید پرهیز کنید']},
{min:2.5,max:3.5,text:'شما بین تجربه‌های جدید و روش‌های آشنا تعادل دارید.',strengths:['کنجکاوی متعادل'],challenges:['گاهی دودل می‌شوید']},
{min:3.5,max:5,text:'شما کنجکاو، خلاق و اهل تجربه‌های جدید هستید.',strengths:['خلاقیت','کنجکاوی'],challenges:['ممکن است از واقعیت‌های عملی فاصله بگیرید']}]}],
questions:W([
{id:'q1',dimension:'extraversion',text:'در جمع‌های شلوغ احساس انرژی می‌کنم.'},
{id:'q2',dimension:'extraversion',text:'ترجیح می‌دهم وقت زیادی را تنها بگذرانم.',reverse:true},
{id:'q3',dimension:'extraversion',text:'در شروع گفتگو با غریبه‌ها راحت هستم.'},
{id:'q4',dimension:'agreeableness',text:'به راحتی می‌توانم خودم را جای دیگران بگذارم.'},
{id:'q5',dimension:'agreeableness',text:'اغلب با دیگران مخالفت می‌کنم.',reverse:true},
{id:'q6',dimension:'agreeableness',text:'برای کمک به دیگران پیش‌قدم می‌شوم.'},
{id:'q7',dimension:'conscientiousness',text:'کارهایم را با دقت و برنامه‌ریزی انجام می‌دهم.'},
{id:'q8',dimension:'conscientiousness',text:'اغلب کارهایم را تا لحظه آخر عقب می‌اندازم.',reverse:true},
{id:'q9',dimension:'conscientiousness',text:'به جزئیات اهمیت زیادی می‌دهم.'},
{id:'q10',dimension:'neuroticism',text:'اغلب نگران مسائل مختلف هستم.'},
{id:'q11',dimension:'neuroticism',text:'به ندرت احساس ناراحتی یا اضطراب می‌کنم.',reverse:true},
{id:'q12',dimension:'neuroticism',text:'در موقعیت‌های فشار، زود مضطرب می‌شوم.'},
{id:'q13',dimension:'openness',text:'از تجربه کردن چیزهای جدید لذت می‌برم.'},
{id:'q14',dimension:'openness',text:'به هنر، ادبیات و ایده‌های انتزاعی علاقه‌مندم.'},
{id:'q15',dimension:'openness',text:'به ندرت به موضوعات جدید فکر می‌کنم.',reverse:true}])
,suggestions:['روزی ۱۵ دقیقه به خودشناسی و نوشتن افکارتان اختصاص دهید.','در موقعیت‌های اجتماعی جدید، گام‌های کوچک بردارید.','تمرین‌های تنفس عمیق و ذهن‌آگاهی را در برنامه روزانه بگنجانید.','از دیگران بازخورد بگیرید تا ابعاد شخصیتی خود را بهتر بشناسید.']},

{id:'mbti',title:'تیپ شخصیتی MBTI',emoji:'🧩',description:'تیپ شخصیتی شما را بر اساس چهار محور: E/I، N/S، T/F، J/P تعیین می‌کند.',category:'شخصیت',duration:5,
dimensions:[
{id:'EI',label:'برون‌گرا (E) / درون‌گرا (I)',interpretations:[
{min:1,max:3,text:'شما به سمت درون‌گرایی (I) متمایل هستید.',strengths:['تفکر عمیق','استقلال'],challenges:['ممکن است در جمع‌های بزرگ خسته شوید']},
{min:3,max:5,text:'شما به سمت برون‌گرایی (E) متمایل هستید.',strengths:['ارتباط آسان','انرژی اجتماعی'],challenges:['ممکن است از تنهایی پرهیز کنید']}]},
{id:'SN',label:'شهودی (N) / حسی (S)',interpretations:[
{min:1,max:3,text:'شما به سمت حسی بودن (S) متمایل هستید.',strengths:['عمل‌گرایی','توجه به جزئیات'],challenges:['ممکن است ایده‌های انتزاعی را کمتر دنبال کنید']},
{min:3,max:5,text:'شما به سمت شهودی بودن (N) متمایل هستید.',strengths:['خلاقیت','تفکر مفهومی'],challenges:['ممکن است از جزئیات عملی غافل شوید']}]},
{id:'TF',label:'متفکر (T) / احساسی (F)',interpretations:[
{min:1,max:3,text:'شما به سمت احساسی بودن (F) متمایل هستید.',strengths:['همدلی','توجه به روابط'],challenges:['ممکن است در تصمیم‌های سخت دودل شوید']},
{min:3,max:5,text:'شما به سمت متفکر بودن (T) متمایل هستید.',strengths:['تحلیل‌گری','عینیت'],challenges:['ممکن است احساسات دیگران را کمتر در نظر بگیرید']}]},
{id:'JP',label:'قضاوت‌گر (J) / ادراکی (P)',interpretations:[
{min:1,max:3,text:'شما به سمت ادراکی بودن (P) متمایل هستید.',strengths:['انعطاف','سازگاری'],challenges:['ممکن است در پیگیری اهداف پراکنده شوید']},
{min:3,max:5,text:'شما به سمت قضاوت‌گر بودن (J) متمایل هستید.',strengths:['نظم','برنامه‌ریزی'],challenges:['ممکن است در برابر تغییر مقاومت کنید']}]}],
questions:W([
{id:'q1',dimension:'EI',text:'در جمع‌های شلوغ انرژی می‌گیرم.'},
{id:'q2',dimension:'EI',text:'وقت گذراندن با افراد جدید برایم خوشایند است.'},
{id:'q3',dimension:'EI',text:'ترجیح می‌دهم در جمع‌های بزرگ ساکت بمانم.',reverse:true},
{id:'q4',dimension:'EI',text:'در گفتگو با غریبه‌ها پیش‌قدم می‌شوم.'},
{id:'q5',dimension:'SN',text:'به جزئیات محسوس و واقعی بیشتر از ایده‌های انتزاعی توجه می‌کنم.',reverse:true},
{id:'q6',dimension:'SN',text:'اغلب به معنا و مفهوم پشت چیزها فکر می‌کنم.'},
{id:'q7',dimension:'SN',text:'به‌جای خیال‌پردازی، ترجیح می‌دهم به واقعیت‌های عینی بپردازم.',reverse:true},
{id:'q8',dimension:'SN',text:'ایده‌های نو و خلاقانه برایم جذاب هستند.'},
{id:'q9',dimension:'TF',text:'در تصمیم‌گیری، منطق را بر احساسات ترجیح می‌دهم.'},
{id:'q10',dimension:'TF',text:'در مواجهه با مشکلات دیگران، بیشتر به احساساتشان توجه می‌کنم.',reverse:true},
{id:'q11',dimension:'TF',text:'تحلیل و استدلال برایم مهم‌تر از هماهنگی عاطفی است.'},
{id:'q12',dimension:'TF',text:'تصمیم‌ها را بر اساس تأثیرشان بر افراد می‌گیرم.',reverse:true},
{id:'q13',dimension:'JP',text:'دوست دارم برنامه‌هایم از قبل مشخص باشند.'},
{id:'q14',dimension:'JP',text:'انعطاف‌پذیری را به برنامه‌ریزی سفت‌وسخت ترجیح می‌دهم.',reverse:true},
{id:'q15',dimension:'JP',text:'کارها را زودتر تمام می‌کنم تا آخرین لحظه.'},
{id:'q16',dimension:'JP',text:'از تغییر ناگهانی برنامه‌ها لذت می‌برم.',reverse:true}])
,suggestions:['تیپ شخصیتی خود را بشناسید و نقاط قوت آن را به کار بگیرید.','در موقعیت‌هایی خارج از تیپ خود، انعطاف نشان دهید.','به تفاوت‌های تیپ خود با دیگران احترام بگذارید.','یادتان باشد MBTI یک چارچوب ساده‌شده است.']},

{id:'ei',title:'هوش هیجانی',emoji:'💝',description:'توانایی شناخت، مدیریت و درک هیجانات خود و دیگران را می‌سنجد.',category:'هیجانات',duration:4,
dimensions:[
{id:'selfAwareness',label:'خودآگاهی',interpretations:[
{min:1,max:2.5,text:'شناخت شما از هیجانات خود نیاز به تقویت دارد.',strengths:['صداقت در خودکاوی'],challenges:['ممکن است علت احساساتتان را ندانید']},
{min:2.5,max:3.5,text:'شما تا حدی هیجانات خود را می‌شناسید.',strengths:['آگاهی نسبی'],challenges:['گاهی در تشخیص احساسات ابهام دارید']},
{min:3.5,max:5,text:'شما خودآگاهی هیجانی بالایی دارید.',strengths:['شناخت دقیق احساسات','خودکاوی'],challenges:['ممکن است بیش از حد در خود غرق شوید']}]},
{id:'selfRegulation',label:'خودتنظیمی',interpretations:[
{min:1,max:2.5,text:'کنترل هیجانات برای شما چالش‌برانگیز است.',strengths:['احساسات اصیل'],challenges:['ممکن است واکنش‌های تکانشی داشته باشید']},
{min:2.5,max:3.5,text:'شما تا حدی می‌توانید هیجانات خود را مدیریت کنید.',strengths:['تعادل نسبی'],challenges:['در فشار ممکن است کنترل را از دست بدهید']},
{min:3.5,max:5,text:'شما در مدیریت هیجانات خود توانمند هستید.',strengths:['آرامش در بحران','خودکنترلی'],challenges:['ممکن است احساسات خود را سرکوب کنید']}]},
{id:'empathy',label:'همدلی',interpretations:[
{min:1,max:2.5,text:'درک احساسات دیگران برای شما دشوار است.',strengths:['تمرکز بر منطق'],challenges:['ممکن است دیگران را سرد ببینید']},
{min:2.5,max:3.5,text:'شما تا حدی احساسات دیگران را درک می‌کنید.',strengths:['تعادل عاطفی-منطقی'],challenges:['گاهی در همدلی دقیق دچار تردید می‌شوید']},
{min:3.5,max:5,text:'شما همدلی بالایی دارید.',strengths:['همدلی قوی','روابط گرم'],challenges:['ممکن است بیش از حد تحت تأثیر احساسات دیگران قرار بگیرید']}]}],
questions:W([
{id:'q1',dimension:'selfAwareness',text:'می‌توانم احساسات خودم را در لحظه تشخیص دهم.'},
{id:'q2',dimension:'selfAwareness',text:'می‌دانم چه موقعیت‌هایی باعث ناراحتی من می‌شود.'},
{id:'q3',dimension:'selfAwareness',text:'اغلب بدون اینکه بدانم چرا، احساس بدی پیدا می‌کنم.',reverse:true},
{id:'q4',dimension:'selfAwareness',text:'نقاط قوت و ضعف خود را به‌خوبی می‌شناسم.'},
{id:'q5',dimension:'selfRegulation',text:'وقتی عصبانی می‌شوم، می‌توانم خودم را کنترل کنم.'},
{id:'q6',dimension:'selfRegulation',text:'در موقعیت‌های دشوار، آرامش خود را حفظ می‌کنم.'},
{id:'q7',dimension:'selfRegulation',text:'اغلب بدون فکر کردن به عواقب، واکنش نشان می‌دهم.',reverse:true},
{id:'q8',dimension:'selfRegulation',text:'می‌توانم احساسات منفی‌ام را مدیریت کنم.'},
{id:'q9',dimension:'empathy',text:'می‌توانم احساسات دیگران را از چهره‌شان تشخیص دهم.'},
{id:'q10',dimension:'empathy',text:'وقتی کسی ناراحت است، به او توجه می‌کنم.'},
{id:'q11',dimension:'empathy',text:'درک احساسات دیگران برایم دشوار است.',reverse:true},
{id:'q12',dimension:'empathy',text:'به راحتی می‌توانم خودم را جای دیگران بگذارم.'}])
,suggestions:['روزی چند بار احساسات خود را نام‌گذاری کنید.','در لحظات تنش، تکنیک تنفس ۴-۷-۸ را تمرین کنید.','گوش دادن فعال را در گفتگوها تمرین کنید.','نوشتن روزانه افکار می‌تواند خودآگاهی را تقویت کند.']},

{id:'self-esteem',title:'عزت نفس',emoji:'🌟',description:'میزان ارزشمندی، اعتماد به خود و پذیرش خود را بررسی می‌کند.',category:'خودشناسی',duration:3,
dimensions:[
{id:'selfWorth',label:'ارزشمندی خود',interpretations:[
{min:1,max:2.5,text:'احساس ارزشمندی شما نیاز به تقویت دارد.',strengths:['خودکاوی'],challenges:['ممکن است خود را کمتر از دیگران ببینید']},
{min:2.5,max:3.5,text:'شما ارزشمندی خود را تا حدی باور دارید.',strengths:['خودآگاهی نسبی'],challenges:['گاهی در ارزش خود تردید می‌کنید']},
{min:3.5,max:5,text:'شما احساس ارزشمندی قوی دارید.',strengths:['عزت نفس بالا','پذیرش خود'],challenges:['ممکن است گاهی مغرور به نظر برسید']}]},
{id:'selfConfidence',label:'اعتماد به خود',interpretations:[
{min:1,max:2.5,text:'اعتماد به خود شما در موقعیت‌های جدید پایین است.',strengths:['احتیاط'],challenges:['ممکن است از تصمیم‌گیری بترسید']},
{min:2.5,max:3.5,text:'شما اعتماد به خود متوسطی دارید.',strengths:['تعادل'],challenges:['در موقعیت‌های چالشی ممکن است دودل شوید']},
{min:3.5,max:5,text:'شما اعتماد به خود بالایی دارید.',strengths:['قاطعیت','جسارت'],challenges:['ممکن است گاهی ریسک‌های زیاد کنید']}]}],
questions:W([
{id:'q1',dimension:'selfWorth',text:'احساس می‌کنم فرد ارزشمندی هستم.'},
{id:'q2',dimension:'selfWorth',text:'اغلب خودم را کمتر از دیگران می‌بینم.',reverse:true},
{id:'q3',dimension:'selfWorth',text:'به توانایی‌های خودم اطمینان دارم.'},
{id:'q4',dimension:'selfWorth',text:'احساس می‌کنم دیگران مرا دوست دارند.'},
{id:'q5',dimension:'selfWorth',text:'اغلب خودم را سرزنش می‌کنم.',reverse:true},
{id:'q6',dimension:'selfWorth',text:'خودم را همان‌گونه که هستم می‌پذیرم.'},
{id:'q7',dimension:'selfConfidence',text:'در موقعیت‌های جدید، با اعتماد به نفس عمل می‌کنم.'},
{id:'q8',dimension:'selfConfidence',text:'از تصمیم‌گیری در جمع می‌ترسم.',reverse:true},
{id:'q9',dimension:'selfConfidence',text:'نظر خودم را با اطمینان بیان می‌کنم.'},
{id:'q10',dimension:'selfConfidence',text:'در مواجهه با چالش‌ها، خودم را باور دارم.'},
{id:'q11',dimension:'selfConfidence',text:'از اشتباه کردن می‌ترسم.',reverse:true},
{id:'q12',dimension:'selfConfidence',text:'برای رسیدن به اهدافم، خودم را توانمند می‌بینم.'}])
,suggestions:['هر شب سه دستاورد کوچک روزتان را بنویسید.','تمرین کنید در موقعیت‌های کوچک «نه» بگویید.','از مقایسه خود با دیگران بپرهیزید.','به خودتان همان‌گونه که به یک دوست خوب نگاه می‌کنید، نگاه کنید.']},

{id:'stress',title:'استرس و اضطراب',emoji:'😰',description:'میزان تجربه استرس، اضطراب و راهبردهای مقابله‌ای شما را ارزیابی می‌کند.',category:'سلامت روان',duration:4,
dimensions:[
{id:'anxiety',label:'اضطراب',interpretations:[
{min:1,max:2.5,text:'شما اضطراب کمی تجربه می‌کنید و معمولاً آرام هستید.',strengths:['آرامش'],challenges:['ممکن است علائم اولیه اضطراب را نادیده بگیرید']},
{min:2.5,max:3.5,text:'شما گاهی اضطراب خفیف را تجربه می‌کنید که طبیعی است.',strengths:['آگاهی از تنش'],challenges:['در موقعیت‌های خاص ممکن است بیشتر شود']},
{min:3.5,max:5,text:'شما اضطراب قابل‌توجهی را تجربه می‌کنید.',strengths:['حساسیت به علائم'],challenges:['ممکن است اضطراب بر زندگی روزمره اثر بگذارد']}]},
{id:'stressReaction',label:'واکنش به استرس',interpretations:[
{min:1,max:2.5,text:'شما در برابر استرس واکنش‌های شدید نشان نمی‌دهید.',strengths:['تاب‌آوری'],challenges:['ممکن است گاهی استرس را نادیده بگیرید']},
{min:2.5,max:3.5,text:'شما در شرایط فشار واکنش‌های متوسطی نشان می‌دهید.',strengths:['تعادل نسبی'],challenges:['در فشار شدید ممکن است تمرکز کاهش یابد']},
{min:3.5,max:5,text:'شما در برابر استرس واکنش‌های شدیدی نشان می‌دهید.',strengths:['احساس پاسخ‌دهی'],challenges:['ممکن است خواب و اشتهایتان تغییر کند']}]},
{id:'coping',label:'راهبردهای مقابله',interpretations:[
{min:1,max:2.5,text:'راهبردهای مقابله‌ای شما نیاز به تقویت دارند.',strengths:['احساس نیاز به تغییر'],challenges:['ممکن است در برابر استرس بی‌پناه بمانید']},
{min:2.5,max:3.5,text:'شما تا حدی از راهبردهای مقابله‌ای استفاده می‌کنید.',strengths:['تلاش برای مقابله'],challenges:['ممکن است راهبردهای سالم را کمتر بشناسید']},
{min:3.5,max:5,text:'شما راهبردهای مقابله‌ای سالمی دارید.',strengths:['تاب‌آوری','مقابله سالم'],challenges:['ممکن است گاهی به مقابله بیش از حد تکیه کنید']}]}],
questions:W([
{id:'q1',dimension:'anxiety',text:'اغلب احساس تنش و نگرانی دارم.'},
{id:'q2',dimension:'anxiety',text:'در موقعیت‌های جدید، دچار اضطراب می‌شوم.'},
{id:'q3',dimension:'anxiety',text:'به سختی می‌توانم آرام شوم.'},
{id:'q4',dimension:'anxiety',text:'به ندرت احساس اضطراب می‌کنم.',reverse:true},
{id:'q5',dimension:'anxiety',text:'اغلب دلشوره و نگرانی بی‌دلیل دارم.'},
{id:'q6',dimension:'stressReaction',text:'وقتی تحت فشار هستم، تمرکزم را از دست می‌دهم.'},
{id:'q7',dimension:'stressReaction',text:'در شرایط فشار، خواب و اشتها‌ی‌ام تغییر می‌کند.'},
{id:'q8',dimension:'stressReaction',text:'در برابر استرس، واکنش‌های هیجانی شدید نشان می‌دهم.'},
{id:'q9',dimension:'stressReaction',text:'زیر فشار، سریع عصبانی می‌شوم.',reverse:true},
{id:'q10',dimension:'coping',text:'وقتی استرس دارم، به ورزش یا پیاده‌روی می‌پردازم.'},
{id:'q11',dimension:'coping',text:'در شرایط دشوار، از حمایت دیگران کمک می‌گیرم.'},
{id:'q12',dimension:'coping',text:'راه‌های سالمی برای آرام کردن خودم دارم.'},
{id:'q13',dimension:'coping',text:'وقتی استرس دارم، به تفریح و سرگرمی می‌پردازم.'},
{id:'q14',dimension:'coping',text:'معمولاً با مشکلات روبه‌رو می‌شوم نه اینکه از آن‌ها فرار کنم.'}])
,suggestions:['تمرین تنفس عمیق شکمی را روزانه ۵ دقیقه انجام دهید.','فعالیت بدنی منظم (حداقل ۳ بار در هفته).','دفترچه یادداشت استرس داشته باشید.','در صورت تداوم علائم، با روان‌شناس مشورت کنید.']},

{id:'attachment',title:'سبک دلبستگی',emoji:'🔗',description:'سبک دلبستگی شما را در روابط عاطفی بررسی می‌کند.',category:'روابط',duration:4,
dimensions:[
{id:'secure',label:'دلبستگی ایمن',interpretations:[
{min:1,max:2.5,text:'شما ممکن است در روابط کاملاً احساس امنیت نکنید.',strengths:['آگاهی از چالش'],challenges:['ممکن است در روابط نزدیک تردید کنید']},
{min:2.5,max:3.5,text:'شما در روابط تعادلی نسبی بین امنیت و ناامنی دارید.',strengths:['تعادل نسبی'],challenges:['در موقعیت‌های خاص ممکن است احساس ناامنی کنید']},
{min:3.5,max:5,text:'شما سبک دلبستگی ایمن دارید.',strengths:['اعتماد','ارتباط سالم'],challenges:['ممکن است سختی‌های دیگران را دست‌کم بگیرید']}]},
{id:'anxious',label:'دلبستگی مضطرب',interpretations:[
{min:1,max:2.5,text:'شما کمتر دچار اضطراب دلبستگی می‌شوید.',strengths:['استقلال عاطفی'],challenges:['ممکن است نیاز دیگران به اطمینان را کمتر درک کنید']},
{min:2.5,max:3.5,text:'شما گاهی در روابط اضطراب دلبستگی را تجربه می‌کنید.',strengths:['حساسیت به رابطه'],challenges:['ممکن است نگران طرد شدن باشید']},
{min:3.5,max:5,text:'شما سبک دلبستگی مضطرب دارید.',strengths:['تعهد بالا','حساسیت به رابطه'],challenges:['ممکن است به تأیید مکرر نیاز داشته باشید']}]},
{id:'avoidant',label:'دلبستگی اجتنابی',interpretations:[
{min:1,max:2.5,text:'شما به‌راحتی به دیگران اعتماد می‌کنید.',strengths:['اعتماد به دیگران'],challenges:['ممکن است بیش از حد به دیگران وابسته شوید']},
{min:2.5,max:3.5,text:'شما گاهی از نزدیکی عاطفی بیش از حد احساس ناراحتی می‌کنید.',strengths:['تعادل نسبی'],challenges:['ممکن است در روابط صمیمی دچار تردید شوید']},
{min:3.5,max:5,text:'شما سبک دلبستگی اجتنابی دارید.',strengths:['استقلال'],challenges:['ممکن است در روابط صمیمی احساس خفگی کنید']}]}],
questions:W([
{id:'q1',dimension:'secure',text:'از نزدیکی عاطفی با دیگران راحت هستم.'},
{id:'q2',dimension:'secure',text:'به شریک عاطفی‌ام اعتماد دارم.'},
{id:'q3',dimension:'secure',text:'در روابط، احساس امنیت می‌کنم.'},
{id:'q4',dimension:'secure',text:'وقتی ناراحت هستم، می‌توانم از دیگران کمک بخواهم.'},
{id:'q5',dimension:'anxious',text:'نگرانم که طرف مقابل مرا ترک کند.'},
{id:'q6',dimension:'anxious',text:'اغلب نیاز به تأیید مکرر دارم.'},
{id:'q7',dimension:'anxious',text:'در روابط، بیش از حد به طرف مقابل وابسته می‌شوم.'},
{id:'q8',dimension:'anxious',text:'اگر طرف مقابل دیر جواب بدهد، نگران می‌شوم.'},
{id:'q9',dimension:'avoidant',text:'از نزدیکی عاطفی بیش از حد می‌گریزم.'},
{id:'q10',dimension:'avoidant',text:'ترجیح می‌دهم در روابط مستقل باشم.'},
{id:'q11',dimension:'avoidant',text:'به سختی به دیگران اعتماد می‌کنم.'},
{id:'q12',dimension:'avoidant',text:'در روابط نزدیک، احساس خفگی می‌کنم.'}])
,suggestions:['درباره نیازهای عاطفی خود صحبت کنید.','الگوهای تکرارشونده در روابط خود را یادداشت کنید.','مهارت‌های ارتباط غیرخشونت‌آمیز را تمرین کنید.','در صورت تکرار الگوهای ناسالم، مشاوره بگیرید.']},

{id:'anxiety',title:'اضطراب اجتماعی',emoji:'🌀',description:'میزان اضطراب شما در موقعیت‌های اجتماعی را می‌سنجد.',category:'سلامت روان',duration:3,
dimensions:[
{id:'socialFear',label:'ترس از قضاوت',interpretations:[
{min:1,max:2.5,text:'شما از قضاوت دیگران کمتر نگران هستید.',strengths:['اعتماد اجتماعی'],challenges:['ممکن است گاهی نظرات دیگران را نادیده بگیرید']},
{min:2.5,max:3.5,text:'شما گاهی نگران قضاوت دیگران هستید.',strengths:['حساسیت اجتماعی'],challenges:['ممکن است در موقعیت‌های خاص دچار تردید شوید']},
{min:3.5,max:5,text:'شما اغلب نگران قضاوت دیگران هستید.',strengths:['آگاهی اجتماعی'],challenges:['ممکن است از موقعیت‌های اجتماعی اجتناب کنید']}]},
{id:'avoidance',label:'اجتناب اجتماعی',interpretations:[
{min:1,max:2.5,text:'شما از موقعیت‌های اجتماعی اجتناب نمی‌کنید.',strengths:['جسارت اجتماعی'],challenges:['ممکن است گاهی بیش از حد ریسک کنید']},
{min:2.5,max:3.5,text:'شما گاهی از موقعیت‌های اجتماعی اجتناب می‌کنید.',strengths:['احتیاط متعادل'],challenges:['ممکن است فرصت‌های اجتماعی را از دست بدهید']},
{min:3.5,max:5,text:'شما اغلب از موقعیت‌های اجتماعی اجتناب می‌کنید.',strengths:['احساس نیاز به مراقبت'],challenges:['ممکن است فرصت‌های مهم را از دست بدهید']}]},
{id:'physical',label:'علائم جسمانی',interpretations:[
{min:1,max:2.5,text:'شما علائم جسمانی اضطراب را کمتر تجربه می‌کنید.',strengths:['آرامش جسمانی'],challenges:['ممکن است علائم خفیف را نادیده بگیرید']},
{min:2.5,max:3.5,text:'شما گاهی علائم جسمانی اضطراب را تجربه می‌کنید.',strengths:['آگاهی از بدن'],challenges:['در موقعیت‌های خاص ممکن است تشدید شود']},
{min:3.5,max:5,text:'شما اغلب علائم جسمانی اضطراب را تجربه می‌کنید.',strengths:['حساسیت به بدن'],challenges:['ممکن است علائم بر زندگی روزمره اثر بگذارد']}]}],
questions:W([
{id:'q1',dimension:'socialFear',text:'نگرانم دیگران درباره من چه فکری می‌کنند.'},
{id:'q2',dimension:'socialFear',text:'از صحبت کردن در جمع می‌ترسم.'},
{id:'q3',dimension:'socialFear',text:'نگرانم اشتباهی مرتکب شوم که دیگران ببینند.'},
{id:'q4',dimension:'socialFear',text:'در موقعیت‌های جدید اجتماعی احساس راحتی می‌کنم.',reverse:true},
{id:'q5',dimension:'avoidance',text:'از موقعیت‌های اجتماعی که نمی‌شناسم اجتناب می‌کنم.'},
{id:'q6',dimension:'avoidance',text:'ترجیح می‌دهم در خانه بمانم تا به مهمانی بروم.'},
{id:'q7',dimension:'avoidance',text:'در جمع‌های ناآشنا ساکت می‌مانم.'},
{id:'q8',dimension:'avoidance',text:'به راحتی با افراد جدید آشنا می‌شوم.',reverse:true},
{id:'q9',dimension:'physical',text:'در موقعیت‌های اجتماعی قلبم تند می‌زند.'},
{id:'q10',dimension:'physical',text:'در جمع، دست‌هایم عرق می‌کند یا می‌لرزد.'},
{id:'q11',dimension:'physical',text:'در موقعیت‌های اجتماعی دچار تنگی نفس می‌شوم.'},
{id:'q12',dimension:'physical',text:'در جمع‌ها احساس آرامش جسمانی دارم.',reverse:true}])
,suggestions:['به‌تدریج خود را در معرض موقعیت‌های اجتماعی قرار دهید.','تکنیک‌های تنفس و آرام‌سازی را تمرین کنید.','روی افکار منفی درباره قضاوت دیگران کار کنید.','در صورت شدت علائم، با روان‌شناس مشورت کنید.']},

{id:'depression',title:'خودارزیابی افسردگی',emoji:'💙',description:'علائم شایع افسردگی را در دو هفته گذشته بررسی می‌کند.',category:'سلامت روان',duration:3,
dimensions:[
{id:'mood',label:'خلق و احساس',interpretations:[
{min:1,max:2.5,text:'خلق شما نسبتاً پایدار است.',strengths:['تعادل خلقی'],challenges:['ممکن است گاهی افت انرژی داشته باشید']},
{min:2.5,max:3.5,text:'شما گاهی احساس غم یا بی‌حوصلگی می‌کنید.',strengths:['آگاهی از حال خود'],challenges:['ممکن است انگیزه‌تان کم شود']},
{min:3.5,max:5,text:'شما اغلب احساس غم، ناامیدی یا بی‌حوصلگی می‌کنید.',strengths:['حساسیت به حال خود'],challenges:['بهتر است با روان‌شناس مشورت کنید']}]},
{id:'energy',label:'انرژی و انگیزه',interpretations:[
{min:1,max:2.5,text:'انرژی و انگیزه شما در سطح مطلوب است.',strengths:['انرژی خوب'],challenges:['ممکن است گاهی خسته شوید']},
{min:2.5,max:3.5,text:'انرژی شما نوسان دارد.',strengths:['آگاهی از نوسان'],challenges:['ممکن است برخی روزها بی‌انگیزه شوید']},
{min:3.5,max:5,text:'شما اغلب احساس خستگی و بی‌انگیزگی می‌کنید.',strengths:['توجه به نیاز خود'],challenges:['بهتر است با متخصص مشورت کنید']}]},
{id:'interest',label:'علاقه به فعالیت‌ها',interpretations:[
{min:1,max:2.5,text:'شما از فعالیت‌های روزمره لذت می‌برید.',strengths:['علاقه سالم'],challenges:['ممکن است گاهی بی‌انگیزه شوید']},
{min:2.5,max:3.5,text:'لذت شما از فعالیت‌ها تا حدی کاهش یافته.',strengths:['توجه به تغییر'],challenges:['ممکن است برخی فعالیت‌ها بی‌معنی شوند']},
{min:3.5,max:5,text:'شما اغلب از فعالیت‌هایی که قبلاً لذت می‌بردید لذت نمی‌برید.',strengths:['صداقت با خود'],challenges:['بهتر است با روان‌شناس مشورت کنید']}]}],
questions:W([
{id:'q1',dimension:'mood',text:'در دو هفته گذشته، اغلب احساس غم یا ناامیدی داشته‌ام.'},
{id:'q2',dimension:'mood',text:'احساس می‌کنم آینده‌ای روشن ندارم.'},
{id:'q3',dimension:'mood',text:'اغلب احساس بی‌ارزشی می‌کنم.'},
{id:'q4',dimension:'mood',text:'معمولاً خلق من متعادل است.',reverse:true},
{id:'q5',dimension:'energy',text:'اغلب احساس خستگی مفرط می‌کنم.'},
{id:'q6',dimension:'energy',text:'انگیزه انجام کارهای روزمره را ندارم.'},
{id:'q7',dimension:'energy',text:'به‌راحتی از خواب بیدار می‌شوم و انرژی دارم.',reverse:true},
{id:'q8',dimension:'energy',text:'احساس می‌کنم همه چیز برایم سنگین است.'},
{id:'q9',dimension:'interest',text:'از فعالیت‌هایی که قبلاً لذت می‌بردم لذت نمی‌برم.'},
{id:'q10',dimension:'interest',text:'اغلب تمایل دارم تنها باشم و از جمع فاصله بگیرم.'},
{id:'q11',dimension:'interest',text:'به فعالیت‌های جدید علاقه دارم.',reverse:true},
{id:'q12',dimension:'interest',text:'احساس بی‌حوصلگی و کسالت می‌کنم.'}])
,suggestions:['با یک روان‌شناس یا مشاور صحبت کنید - این نشانه قدرت است.','فعالیت بدنی سبک را در برنامه بگنجانید.','با دوستان یا خانواده نزدیک در تماس باشید.','خواب منظم و تغذیه سالم را جدی بگیرید.']},

{id:'burnout',title:'فرسودگی شغلی',emoji:'🔥',description:'میزان فرسودگی، خستگی هیجانی و بی‌انگیزگی در کار را می‌سنجد.',category:'شغل و حرفه',duration:4,
dimensions:[
{id:'exhaustion',label:'خستگی هیجانی',interpretations:[
{min:1,max:2.5,text:'شما خستگی هیجانی کمی تجربه می‌کنید.',strengths:['انرژی هیجانی'],challenges:['ممکن است خستگی طبیعی را نادیده بگیرید']},
{min:2.5,max:3.5,text:'شما گاهی خستگی هیجانی را تجربه می‌کنید.',strengths:['آگاهی از حال خود'],challenges:['ممکن است در روزهای پرکار خسته شوید']},
{min:3.5,max:5,text:'شما خستگی هیجانی قابل‌توجهی را تجربه می‌کنید.',strengths:['توجه به نیاز خود'],challenges:['ممکن است احساس تخلیه انرژی کنید']}]},
{id:'cynicism',label:'بی‌تفاوتی',interpretations:[
{min:1,max:2.5,text:'شما نسبت به کار نگاه مثبتی دارید.',strengths:['انگیزه سالم'],challenges:['ممکن است گاهی ناامید شوید']},
{min:2.5,max:3.5,text:'شما گاهی نسبت به کار احساس بی‌تفاوتی می‌کنید.',strengths:['صداقت با خود'],challenges:['ممکن است انگیزه‌تان کاهش یابد']},
{min:3.5,max:5,text:'شما نسبت به کار احساس بی‌تفاوتی می‌کنید.',strengths:['آگاهی از وضعیت'],challenges:['ممکن است معنای کار را گم کنید']}]},
{id:'efficacy',label:'کارآمدی',interpretations:[
{min:1,max:2.5,text:'احساس کارآمدی شما در کار پایین است.',strengths:['صداقت'],challenges:['ممکن است احساس بی‌کفایتی کنید']},
{min:2.5,max:3.5,text:'شما تا حدی احساس کارآمدی می‌کنید.',strengths:['تعادل نسبی'],challenges:['گاهی در انجام کارها تردید می‌کنید']},
{min:3.5,max:5,text:'شما احساس کارآمدی بالایی در کار خود دارید.',strengths:['اعتماد حرفه‌ای','توانمندی'],challenges:['ممکن است بیش از حد به خود فشار بیاورید']}]}],
questions:W([
{id:'q1',dimension:'exhaustion',text:'در پایان روز کاری احساس تخلیه کامل می‌کنم.'},
{id:'q2',dimension:'exhaustion',text:'صبح‌ها با خستگی از خواب بیدار می‌شوم.'},
{id:'q3',dimension:'exhaustion',text:'کار کردن با افراد دیگر برایم خسته‌کننده است.'},
{id:'q4',dimension:'exhaustion',text:'حتی بعد از استراحت هم انرژی‌ام برنمی‌گردد.'},
{id:'q5',dimension:'cynicism',text:'نسبت به کارم احساس بی‌علاقگی می‌کنم.'},
{id:'q6',dimension:'cynicism',text:'دیگر برایم مهم نیست که در کارم چه اتفاقی می‌افتد.'},
{id:'q7',dimension:'cynicism',text:'دیگر از شغل یا تحصیلم لذت نمی‌برم.'},
{id:'q8',dimension:'cynicism',text:'نسبت به آینده شغلی‌ام خوش‌بین هستم.',reverse:true},
{id:'q9',dimension:'efficacy',text:'احساس می‌کنم در کارم مؤثر و کارآمد هستم.',reverse:true},
{id:'q10',dimension:'efficacy',text:'می‌توانم مشکلات کاری‌ام را به‌خوبی حل کنم.',reverse:true},
{id:'q11',dimension:'efficacy',text:'احساس می‌کنم کارهایم بی‌فایده است.'},
{id:'q12',dimension:'efficacy',text:'از دستاوردهای کاری‌ام احساس رضایت می‌کنم.',reverse:true}])
,suggestions:['مرز مشخصی بین کار و زندگی شخصی تعیین کنید.','زمان‌هایی برای استراحت واقعی در روز بگنجانید.','با مدیر یا همکاران درباره حجم کار صحبت کنید.','به دنبال تعادل جدید بین کار و زندگی باشید.']},

{id:'love-language',title:'زبان عشق',emoji:'💕',description:'نوع زبان عشق شما را در روابط تعیین می‌کند.',category:'روابط',duration:3,
dimensions:[
{id:'words',label:'کلمات تأییدی',interpretations:[
{min:1,max:2.5,text:'کلمات تأییدی اولویت اول شما نیستند.',strengths:['کم‌توجهی به تعریف'],challenges:['ممکن است از تعریف و تشویق غافل شوید']},
{min:2.5,max:3.5,text:'کلمات تأییدی تا حدی برای شما مهم‌اند.',strengths:['تعادل'],challenges:['گاهی به تأیید نیاز دارید']},
{min:3.5,max:5,text:'کلمات تأییدی زبان اصلی عشق شماست.',strengths:['ارزش‌گذاری به کلام'],challenges:['ممکن است بدون تعریف احساس بی‌ارزشی کنید']}]},
{id:'time',label:'زمان با کیفیت',interpretations:[
{min:1,max:2.5,text:'زمان با کیفیت اولویت اول شما نیست.',strengths:['استقلال'],challenges:['ممکن است از حضور کامل غافل شوید']},
{min:2.5,max:3.5,text:'زمان با کیفیت تا حدی برای شما مهم است.',strengths:['تعادل'],challenges:['گاهی حضور کامل را فراموش می‌کنید']},
{min:3.5,max:5,text:'زمان با کیفیت زبان اصلی عشق شماست.',strengths:['حضور کامل'],challenges:['ممکن است بدون زمان مشترک احساس فاصله کنید']}]},
{id:'gifts',label:'هدیه',interpretations:[
{min:1,max:2.5,text:'هدیه اولویت اول شما نیست.',strengths:['کم‌توجهی به مادیات'],challenges:['ممکن است از هدیه‌های نمادین غافل شوید']},
{min:2.5,max:3.5,text:'هدیه تا حدی برای شما مهم است.',strengths:['تعادل'],challenges:['گاهی هدیه‌های نمادین را فراموش می‌کنید']},
{min:3.5,max:5,text:'هدیه زبان اصلی عشق شماست.',strengths:['توجه به نمادها'],challenges:['ممکن است بدون هدیه احساس بی‌توجهی کنید']}]},
{id:'service',label:'خدمت و کمک',interpretations:[
{min:1,max:2.5,text:'خدمت اولویت اول شما نیست.',strengths:['استقلال'],challenges:['ممکن است از کمک‌های عملی غافل شوید']},
{min:2.5,max:3.5,text:'خدمت تا حدی برای شما مهم است.',strengths:['تعادل'],challenges:['گاهی به کمک عملی نیاز دارید']},
{min:3.5,max:5,text:'خدمت زبان اصلی عشق شماست.',strengths:['عمل‌گرایی در عشق'],challenges:['ممکن است بدون کمک عملی احساس بی‌توجهی کنید']}]},
{id:'touch',label:'لمس و تماس',interpretations:[
{min:1,max:2.5,text:'لمس اولویت اول شما نیست.',strengths:['استقلال جسمی'],challenges:['ممکن است از تماس فیزیکی غافل شوید']},
{min:2.5,max:3.5,text:'لمس تا حدی برای شما مهم است.',strengths:['تعادل'],challenges:['گاهی به تماس فیزیکی نیاز دارید']},
{min:3.5,max:5,text:'لمس زبان اصلی عشق شماست.',strengths:['حضور فیزیکی'],challenges:['ممکن است بدون تماس فیزیکی احساس فاصله کنید']}]}],
questions:W([
{id:'q1',dimension:'words',text:'وقتی کسی از من تعریف می‌کند احساس خوبی دارم.'},
{id:'q2',dimension:'words',text:'کلمات محبت‌آمیز برایم بسیار مهم‌اند.'},
{id:'q3',dimension:'time',text:'دوست دارم زمان زیادی را با عزیزانم بگذرانم.'},
{id:'q4',dimension:'time',text:'وقتی کسی وقتش را به من اختصاص می‌دهد احساس ارزشمندی می‌کنم.'},
{id:'q5',dimension:'gifts',text:'هدیه گرفتن از عزیزان برایم مهم است.'},
{id:'q6',dimension:'gifts',text:'هدیه‌های کوچک هم برایم ارزشمند هستند.'},
{id:'q7',dimension:'service',text:'وقتی کسی در کارهایم به من کمک می‌کند احساس محبت می‌کنم.'},
{id:'q8',dimension:'service',text:'کمک عملی دیگران برایم نشانه عشق است.'},
{id:'q9',dimension:'touch',text:'بغل کردن و تماس فیزیکی برایم مهم است.'},
{id:'q10',dimension:'touch',text:'وقتی کسی مرا در آغوش می‌گیرد احساس آرامش می‌کنم.'}])
,suggestions:['زبان عشق خود و شریک عاطفی‌تان را بشناسید.','از زبان عشق شریک خود استفاده کنید.','درباره نیازهای عاطفی خود صریح صحبت کنید.','هر کس زبان عشق متفاوتی دارد.']},

{id:'assertiveness',title:'قاطعیت',emoji:'🗣️',description:'توانایی بیان نظرها و مرزهای شخصی را می‌سنجد.',category:'روابط',duration:3,
dimensions:[
{id:'express',label:'بیان نظر',interpretations:[
{min:1,max:2.5,text:'بیان نظر برای شما چالش‌برانگیز است.',strengths:['احتیاط'],challenges:['ممکن است نظراتتان را برای خود نگه دارید']},
{min:2.5,max:3.5,text:'شما تا حدی می‌توانید نظر خود را بیان کنید.',strengths:['تعادل'],challenges:['در موقعیت‌های چالشی ممکن است سکوت کنید']},
{min:3.5,max:5,text:'شما به‌راحتی نظر خود را بیان می‌کنید.',strengths:['قاطعیت','اعتماد'],challenges:['ممکن است گاهی تند به نظر برسید']}]},
{id:'boundaries',label:'مرزهای شخصی',interpretations:[
{min:1,max:2.5,text:'تعیین مرز شخصی برای شما دشوار است.',strengths:['انعطاف'],challenges:['ممکن است «نه» گفتن برایتان سخت باشد']},
{min:2.5,max:3.5,text:'شما تا حدی می‌توانید مرزهای خود را حفظ کنید.',strengths:['تعادل نسبی'],challenges:['گاهی از ترس ناراحتی دیگران، مرزهایتان را نادیده می‌گیرید']},
{min:3.5,max:5,text:'شما مرزهای شخصی‌تان را به‌خوبی حفظ می‌کنید.',strengths:['مرز سالم','احترام به خود'],challenges:['ممکن است گاهی انعطاف کمتری نشان دهید']}]},
{id:'refuse',label:'توانایی «نه» گفتن',interpretations:[
{min:1,max:2.5,text:'گفتن «نه» برای شما بسیار سخت است.',strengths:['مهربانی'],challenges:['ممکن است بیش از حد به دیگران بله بگویید']},
{min:2.5,max:3.5,text:'شما گاهی می‌توانید «نه» بگویید.',strengths:['تعادل نسبی'],challenges:['در موقعیت‌های حساس ممکن است دودل شوید']},
{min:3.5,max:5,text:'شما به‌راحتی و محترمانه «نه» می‌گویید.',strengths:['مرز سالم','اولویت‌بندی'],challenges:['ممکن است گاهی دیگران را ناراحت کنید']}]}],
questions:W([
{id:'q1',dimension:'express',text:'نظرم را در جمع به‌راحتی بیان می‌کنم.'},
{id:'q2',dimension:'express',text:'وقتی با چیزی مخالفم، آن را محترمانه می‌گویم.'},
{id:'q3',dimension:'express',text:'از گفتن نظر مخالف می‌ترسم.',reverse:true},
{id:'q4',dimension:'express',text:'در بحث‌ها می‌توانم از نظر خودم دفاع کنم.'},
{id:'q5',dimension:'boundaries',text:'به‌راحتی می‌توانم به دیگران «نه» بگویم.'},
{id:'q6',dimension:'boundaries',text:'مرزهای شخصی‌ام را با دیگران مشخص می‌کنم.'},
{id:'q7',dimension:'boundaries',text:'وقتی کسی از حدش تجاوز می‌کند، به او تذکر می‌دهم.'},
{id:'q8',dimension:'boundaries',text:'از ترس ناراحتی دیگران، خواسته‌های غیرمنطقی را می‌پذیرم.',reverse:true},
{id:'q9',dimension:'refuse',text:'وقتی درخواستی برایم مناسب نیست، رد می‌کنم.'},
{id:'q10',dimension:'refuse',text:'به‌خاطر دیگران از خواسته‌های خودم صرف‌نظر می‌کنم.',reverse:true},
{id:'q11',dimension:'refuse',text:'«نه» گفتن برایم راحت است.'},
{id:'q12',dimension:'refuse',text:'احساس می‌کنم باید همیشه خواسته دیگران را برآورده کنم.',reverse:true}])
,suggestions:['با موقعیت‌های کوچک تمرین «نه» گفتن را شروع کنید.','از جملات قاطعانه مثل «من ترجیح می‌دهم...» استفاده کنید.','به خودتان یادآوری کنید که احترام به خود مهم است.','بدون احساس گناه نظر خود را بیان کنید.']},

{id:'holland',title:'تیپ شغلی هالند',emoji:'💼',description:'تیپ شغلی شما را بر اساس مدل هالند تعیین می‌کند.',category:'شغل و حرفه',duration:6,
dimensions:[
{id:'realistic',label:'واقع‌گرا (R)',interpretations:[
{min:1,max:3,text:'شما به کارهای عملی و فنی علاقه کمتری دارید.',strengths:['تمرکز بر دیگر حوزه‌ها'],challenges:['ممکن است از کارهای یدی لذت نبرید']},
{min:3,max:5,text:'شما به کارهای عملی، فنی و یدی علاقه دارید.',strengths:['عمل‌گرایی','مهارت یدی'],challenges:['ممکن است از کارهای انتزاعی خسته شوید']}]},
{id:'investigative',label:'جستجوگر (I)',interpretations:[
{min:1,max:3,text:'شما به تحلیل و پژوهش علاقه کمتری دارید.',strengths:['تمرکز بر حوزه‌های دیگر'],challenges:['ممکن است از کارهای تحقیقاتی خسته شوید']},
{min:3,max:5,text:'شما به تحلیل، پژوهش و حل مسائل پیچیده علاقه دارید.',strengths:['تحلیل‌گری','کنجکاوی'],challenges:['ممکن است از کارهای تکراری خسته شوید']}]},
{id:'artistic',label:'هنری (A)',interpretations:[
{min:1,max:3,text:'شما به کارهای هنری علاقه کمتری دارید.',strengths:['تمرکز بر حوزه‌های دیگر'],challenges:['ممکن است از کارهای خلاقانه لذت نبرید']},
{min:3,max:5,text:'شما به کارهای خلاقانه و هنری علاقه دارید.',strengths:['خلاقیت','بیان هنری'],challenges:['ممکن است از کارهای ساختارمند خسته شوید']}]},
{id:'social',label:'اجتماعی (S)',interpretations:[
{min:1,max:3,text:'شما به کارهای اجتماعی علاقه کمتری دارید.',strengths:['تمرکز بر حوزه‌های دیگر'],challenges:['ممکن است از کارهای گروهی خسته شوید']},
{min:3,max:5,text:'شما به کارهای اجتماعی و کمک به دیگران علاقه دارید.',strengths:['همدلی','ارتباط'],challenges:['ممکن است از کارهای انفرادی خسته شوید']}]},
{id:'enterprising',label:'متهور (E)',interpretations:[
{min:1,max:3,text:'شما به کارهای رهبری و تجاری علاقه کمتری دارید.',strengths:['تمرکز بر حوزه‌های دیگر'],challenges:['ممکن است از نقش‌های رهبری لذت نبرید']},
{min:3,max:5,text:'شما به رهبری، فروش و کارآفرینی علاقه دارید.',strengths:['رهبری','جسارت'],challenges:['ممکن است از کارهای یکنواخت خسته شوید']}]},
{id:'conventional',label:'قراردادی (C)',interpretations:[
{min:1,max:3,text:'شما به کارهای سازمان‌یافته علاقه کمتری دارید.',strengths:['تمرکز بر حوزه‌های دیگر'],challenges:['ممکن است از کارهای اداری خسته شوید']},
{min:3,max:5,text:'شما به کارهای منظم و اداری علاقه دارید.',strengths:['نظم','دقت'],challenges:['ممکن است از کارهای بدون ساختار خسته شوید']}]}],
questions:W([
{id:'q1',dimension:'realistic',text:'دوست دارم با ابزار و ماشین‌آلات کار کنم.'},
{id:'q2',dimension:'realistic',text:'کارهای یدی و عملی را ترجیح می‌دهم.'},
{id:'q3',dimension:'realistic',text:'به ورزش و فعالیت‌های بدنی علاقه دارم.'},
{id:'q4',dimension:'investigative',text:'از تحلیل مسائل پیچیده لذت می‌برم.'},
{id:'q5',dimension:'investigative',text:'به پژوهش و کشف چیزهای جدید علاقه دارم.'},
{id:'q6',dimension:'investigative',text:'دوست دارم درباره چرایی پدیده‌ها بدانم.'},
{id:'q7',dimension:'artistic',text:'به هنر و فعالیت‌های خلاقانه علاقه دارم.'},
{id:'q8',dimension:'artistic',text:'دوست دارم با ایده‌های نو کار کنم.'},
{id:'q9',dimension:'artistic',text:'کارهای هنری برایم جذاب هستند.'},
{id:'q10',dimension:'social',text:'از کمک به دیگران لذت می‌برم.'},
{id:'q11',dimension:'social',text:'دوست دارم با افراد مختلف کار کنم.'},
{id:'q12',dimension:'social',text:'به آموزش و مشاوره علاقه دارم.'},
{id:'q13',dimension:'enterprising',text:'دوست دارم رهبری گروهی را بر عهده بگیرم.'},
{id:'q14',dimension:'enterprising',text:'به راه‌اندازی کسب‌وکار علاقه دارم.'},
{id:'q15',dimension:'enterprising',text:'از مذاکره و متقاعد کردن دیگران لذت می‌برم.'},
{id:'q16',dimension:'conventional',text:'کارهای منظم و سازمان‌یافته را ترجیح می‌دهم.'},
{id:'q17',dimension:'conventional',text:'به جزئیات و قوانین اهمیت می‌دهم.'},
{id:'q18',dimension:'conventional',text:'دوست دارم کارهایم ساختار مشخصی داشته باشد.'}])
,suggestions:['حوزه‌هایی که نمره بالاتری گرفتید در اولویت شغلی قرار دهید.','به دنبال مشاغلی باشید که با ترکیب تیپ‌های شما همخوانی دارند.','در انتخاب رشته یا شغل، ترکیب چند تیپ را در نظر بگیرید.','با افراد شاغل در حوزه‌های مورد علاقه‌تان مشورت کنید.']},

{id:'happiness',title:'شادکامی و بهزیستی',emoji:'☀️',description:'میزان شادکامی، رضایت از زندگی و بهزیستی روانی شما را می‌سنجد.',category:'خودشناسی',duration:3,
dimensions:[
{id:'lifeSatisfaction',label:'رضایت از زندگی',interpretations:[
{min:1,max:2.5,text:'رضایت شما از زندگی پایین است.',strengths:['صداقت با خود'],challenges:['ممکن است احساس نارضایتی کنید']},
{min:2.5,max:3.5,text:'شما تا حدی از زندگی راضی هستید.',strengths:['تعادل نسبی'],challenges:['ممکن است برخی جنبه‌های زندگی رضایت‌بخش نباشند']},
{min:3.5,max:5,text:'شما از زندگی خود رضایت بالایی دارید.',strengths:['رضایت','خوش‌بینی'],challenges:['ممکن است گاهی از واقعیت‌ها غافل شوید']}]},
{id:'positiveEmotion',label:'هیجانات مثبت',interpretations:[
{min:1,max:2.5,text:'شما هیجانات مثبت کمی تجربه می‌کنید.',strengths:['آگاهی از حال خود'],challenges:['ممکن است احساس بی‌حوصلگی کنید']},
{min:2.5,max:3.5,text:'شما گاهی هیجانات مثبت را تجربه می‌کنید.',strengths:['تعادل هیجانی'],challenges:['ممکن است در روزهای سخت کمتر شاد باشید']},
{min:3.5,max:5,text:'شما اغلب هیجانات مثبت را تجربه می‌کنید.',strengths:['شادی','انرژی مثبت'],challenges:['ممکن است گاهی سختی‌ها را نادیده بگیرید']}]},
{id:'meaning',label:'معنا و هدف',interpretations:[
{min:1,max:2.5,text:'احساس معنا و هدف در زندگی شما کمرنگ است.',strengths:['جستجوگری'],challenges:['ممکن است احساس بی‌هدفی کنید']},
{min:2.5,max:3.5,text:'شما تا حدی در زندگی احساس معنا و هدف دارید.',strengths:['تعادل نسبی'],challenges:['گاهی در یافتن معنا دچار تردید می‌شوید']},
{min:3.5,max:5,text:'شما در زندگی احساس معنا و هدف قوی دارید.',strengths:['هدفمندی','معناجویی'],challenges:['ممکن است گاهی سختی‌ها را فراموش کنید']}]}],
questions:W([
{id:'q1',dimension:'lifeSatisfaction',text:'از زندگی خودم راضی هستم.'},
{id:'q2',dimension:'lifeSatisfaction',text:'اگر دوباره به دنیا می‌آمدم، همین زندگی را انتخاب می‌کردم.'},
{id:'q3',dimension:'lifeSatisfaction',text:'زندگی‌ام به آنچه می‌خواستم نزدیک است.'},
{id:'q4',dimension:'lifeSatisfaction',text:'از شرایط فعلی زندگی‌ام ناراضی هستم.',reverse:true},
{id:'q5',dimension:'positiveEmotion',text:'اغلب احساس شادی و سرزندگی می‌کنم.'},
{id:'q6',dimension:'positiveEmotion',text:'از چیزهای کوچک لذت می‌برم.'},
{id:'q7',dimension:'positiveEmotion',text:'اغلب احساس امیدواری می‌کنم.'},
{id:'q8',dimension:'positiveEmotion',text:'به ندرت احساس شادی می‌کنم.',reverse:true},
{id:'q9',dimension:'meaning',text:'زندگی‌ام معنای مشخصی دارد.'},
{id:'q10',dimension:'meaning',text:'اهداف روشنی برای آینده دارم.'},
{id:'q11',dimension:'meaning',text:'احساس می‌کنم در زندگی هدفی دارم.'},
{id:'q12',dimension:'meaning',text:'اغلب احساس پوچی می‌کنم.',reverse:true}])
,suggestions:['روزی سه چیز که بابت آن‌ها شکرگزار هستید را بنویسید.','روابط اجتماعی خود را تقویت کنید.','فعالیت‌های معنادار را در برنامه روزانه بگنجانید.','به خودتان اجازه دهید از چیزهای کوچک لذت ببرید.']},

{id:'self-compassion',title:'شفقت به خود',emoji:'🤗',description:'میزان مهربانی، درک و پذیرش شما نسبت به خودتان را می‌سنجد.',category:'خودشناسی',duration:3,
dimensions:[
{id:'kindness',label:'مهربانی با خود',interpretations:[
{min:1,max:2.5,text:'شما با خودتان مهربان نیستید.',strengths:['صداقت'],challenges:['ممکن است خود را سرزنش کنید']},
{min:2.5,max:3.5,text:'شما تا حدی با خود مهربان هستید.',strengths:['تعادل نسبی'],challenges:['در سختی‌ها ممکن است سخت‌گیر شوید']},
{min:3.5,max:5,text:'شما با خودتان مهربان و دلسوز هستید.',strengths:['پذیرش خود','مهربانی'],challenges:['ممکن است گاهی از انتقاد سازنده غافل شوید']}]},
{id:'commonHumanity',label:'انسانیت مشترک',interpretations:[
{min:1,max:2.5,text:'شما در سختی‌ها احساس تنهایی می‌کنید.',strengths:['حساسیت'],challenges:['ممکن است فکر کنید فقط شما مشکل دارید']},
{min:2.5,max:3.5,text:'شما تا حدی می‌دانید دیگران هم سختی دارند.',strengths:['تعادل نسبی'],challenges:['گاهی احساس انزوا می‌کنید']},
{min:3.5,max:5,text:'شما می‌دانید سختی‌ها بخشی از تجربه انسانی است.',strengths:['همدلی','پذیرش'],challenges:['ممکن است گاهی سختی دیگران را دست‌کم بگیرید']}]},
{id:'mindfulness',label:'ذهن‌آگاهی',interpretations:[
{min:1,max:2.5,text:'شما اغلب در گذشته یا آینده غرق می‌شوید.',strengths:['حساسیت'],challenges:['ممکن است از لحظه حال غافل شوید']},
{min:2.5,max:3.5,text:'شما تا حدی در لحظه حال حضور دارید.',strengths:['تعادل نسبی'],challenges:['گاهی افکار مزاحم ذهن‌تان را درگیر می‌کند']},
{min:3.5,max:5,text:'شما در لحظه حال حضور دارید و افکار را بدون قضاوت می‌بینید.',strengths:['آرامش','حضور ذهنی'],challenges:['ممکن است گاهی از واقعیت‌ها فاصله بگیرید']}]}],
questions:W([
{id:'q1',dimension:'kindness',text:'در سختی‌ها با خودم مهربان هستم.'},
{id:'q2',dimension:'kindness',text:'وقتی اشتباه می‌کنم، خودم را سرزنش می‌کنم.',reverse:true},
{id:'q3',dimension:'kindness',text:'به خودم همان‌گونه که به دوستانم نگاه می‌کنم، نگاه می‌کنم.'},
{id:'q4',dimension:'kindness',text:'از خودم انتظارات غیرواقعی دارم.',reverse:true},
{id:'q5',dimension:'commonHumanity',text:'می‌دانم که همه انسان‌ها گاهی اشتباه می‌کنند.'},
{id:'q6',dimension:'commonHumanity',text:'در سختی‌ها احساس تنهایی می‌کنم.',reverse:true},
{id:'q7',dimension:'commonHumanity',text:'می‌دانم که سختی‌ها بخشی از زندگی همه انسان‌هاست.'},
{id:'q8',dimension:'commonHumanity',text:'وقتی مشکلی دارم فکر می‌کنم فقط من این‌طور هستم.',reverse:true},
{id:'q9',dimension:'mindfulness',text:'در لحظه حال حضور دارم.'},
{id:'q10',dimension:'mindfulness',text:'اغلب به گذشته یا آینده فکر می‌کنم.',reverse:true},
{id:'q11',dimension:'mindfulness',text:'احساساتم را بدون قضاوت مشاهده می‌کنم.'},
{id:'q12',dimension:'mindfulness',text:'وقتی ناراحتم، می‌توانم بدون غرق شدن در احساس، آن را ببینم.'}])
,suggestions:['با خودتان مانند یک دوست خوب رفتار کنید.','در لحظات سخت به خود یادآوری کنید که این تجربه انسانی است.','تمرین ذهن‌آگاهی را روزانه انجام دهید.','از انتقاد شدید به خود بپرهیزید.']},

{id:'perfectionism',title:'کمال‌گرایی',emoji:'🎯',description:'میزان استانداردهای بالا، خودانتقادی و ترس از اشتباه شما را می‌سنجد.',category:'خودشناسی',duration:3,
dimensions:[
{id:'standards',label:'استانداردهای بالا',interpretations:[
{min:1,max:2.5,text:'استانداردهای شما واقع‌گرایانه و متعادل است.',strengths:['واقع‌گرایی'],challenges:['ممکن است گاهی اهداف بالاتری داشته باشید']},
{min:2.5,max:3.5,text:'شما استانداردهای نسبتاً بالایی دارید.',strengths:['تلاش برای برتری'],challenges:['ممکن است گاهی از خودتان سخت‌گیر شوید']},
{min:3.5,max:5,text:'استانداردهای شما بسیار بالاست.',strengths:['تلاش بالا','پیگیری'],challenges:['ممکن است به‌سختی از خودتان راضی شوید']}]},
{id:'criticism',label:'خودانتقادی',interpretations:[
{min:1,max:2.5,text:'شما خودتان را به‌طور سالم ارزیابی می‌کنید.',strengths:['خودپذیری'],challenges:['ممکن است گاهی از خودتان غافل شوید']},
{min:2.5,max:3.5,text:'شما تا حدی خودانتقاد هستید.',strengths:['خودآگاهی'],challenges:['گاهی بیش از حد خودتان را سرزنش می‌کنید']},
{min:3.5,max:5,text:'شما اغلب خودتان را به‌شدت نقد می‌کنید.',strengths:['حساسیت به کیفیت'],challenges:['ممکن است به خودتان سخت بگیرید']}]},
{id:'fearMistake',label:'ترس از اشتباه',interpretations:[
{min:1,max:2.5,text:'شما از اشتباه کردن نمی‌ترسید.',strengths:['جسارت','پذیرش'],challenges:['ممکن است گاهی احتیاط کمتری داشته باشید']},
{min:2.5,max:3.5,text:'شما تا حدی از اشتباه کردن می‌ترسید.',strengths:['احتیاط متعادل'],challenges:['گاهی از تجربه‌های جدید پرهیز می‌کنید']},
{min:3.5,max:5,text:'شما از اشتباه کردن به‌شدت می‌ترسید.',strengths:['دقت'],challenges:['ممکن است از فرصت‌های جدید بترسید']}]}],
questions:W([
{id:'q1',dimension:'standards',text:'برای خودم استانداردهای بسیار بالایی تعیین می‌کنم.'},
{id:'q2',dimension:'standards',text:'اگر کاری کامل نباشد، راضی نمی‌شوم.'},
{id:'q3',dimension:'standards',text:'از خودم انتظار دارم بی‌نقص باشم.'},
{id:'q4',dimension:'standards',text:'گاهی اهداف غیرواقعی برای خودم تعیین می‌کنم.'},
{id:'q5',dimension:'criticism',text:'وقتی اشتباه می‌کنم، به‌شدت خودم را سرزنش می‌کنم.'},
{id:'q6',dimension:'criticism',text:'به‌سختی می‌توانم خودم را ببخشم.'},
{id:'q7',dimension:'criticism',text:'اغلب به خودم انتقاد می‌کنم.'},
{id:'q8',dimension:'criticism',text:'از دستاوردهایم به‌راحتی راضی نمی‌شوم.'},
{id:'q9',dimension:'fearMistake',text:'از اشتباه کردن می‌ترسم.'},
{id:'q10',dimension:'fearMistake',text:'به‌خاطر ترس از اشتباه، کارها را به تأخیر می‌اندازم.'},
{id:'q11',dimension:'fearMistake',text:'اگر مطمئن نباشم کاری کامل می‌شود، شروع نمی‌کنم.'},
{id:'q12',dimension:'fearMistake',text:'اشتباه کردن برایم فاجعه است.'}])
,suggestions:['به خودتان یادآوری کنید که بی‌نقصی ممکن نیست.','هدف‌های واقع‌گرایانه تعیین کنید.','اشتباه را بخشی از یادگیری ببینید.','خودتان را همان‌گونه که هستید بپذیرید.']}
];

// ═══════════════════════════════════════════════════════════
let state={view:'home',testId:null,questionIndex:0,answers:{},result:null,searchQuery:'',category:'همه'};

function isPaid(){return localStorage.getItem('psy-global-paid') === '1';}

function generateSessionId(){
  const c='abcdefghijklmnopqrstuvwxyz0123456789';
  let id='';
  for(let i=0;i<12;i++) id+=c[Math.floor(Math.random()*c.length)];
  return id;
}

function go(view,testId){
  if(view==='home'){state={view:'home',testId:null,questionIndex:0,answers:{},result:null,searchQuery:state.searchQuery,category:state.category};}
  else if(view==='intro'){state.view='intro';state.testId=testId;state.answers={};state.questionIndex=0;}
  else if(view==='quiz'){state.view='quiz';state.testId=testId;state.answers={};state.questionIndex=0;}
  else if(view==='payment'){state.view='payment';state.testId=testId;}
  else if(view==='waiting'){state.view='waiting';if(testId)state.testId=testId;}
  else if(view==='result'){
    state.testId=testId;
    const r=localStorage.getItem('psy-result-'+testId);
    if(!r){go('quiz',testId);return;}
    if(!isPaid()){state.view='payment';}
    else{state.view='result';state.result=JSON.parse(r);}
  }
  else if(view==='about'){state.view='about';}
  window.scrollTo(0,0);render();
}

function render(){
  const app=document.getElementById('app');
  if(state.view==='home')app.innerHTML=renderHome();
  else if(state.view==='intro')app.innerHTML=renderIntro();
  else if(state.view==='quiz')app.innerHTML=renderQuiz();
  else if(state.view==='payment')app.innerHTML=renderPayment();
  else if(state.view==='waiting')app.innerHTML=renderWaiting();
  else if(state.view==='result')app.innerHTML=renderResult();
  else if(state.view==='about')app.innerHTML=renderAbout();
}

function renderHome(){
  const cats=Object.keys(CATS);
  const q=state.searchQuery.trim().toLowerCase();
  const filtered=TESTS.filter(t=>(!q||[t.title,t.description,t.category].some(v=>v.toLowerCase().includes(q)))&&(state.category==='همه'||t.category===state.category));
  const icons={'شخصیت':'🧩','هیجانات':'💗','خودشناسی':'🌱','سلامت روان':'🧠','روابط':'🤝','شغل و حرفه':'💼'};
  const paid=isPaid();
  return `
  <section class="psy-hero fade-in">
    <div class="psy-hero-art" aria-hidden="true">🧠</div>
    <div class="relative">
      <span class="psy-kicker">سامانه آنلاین روان‌سنج</span>
      <h1>خودت را بهتر بشناس</h1>
      <p>آزمون‌های روانشناسی، شخصیت و خودشناسی را بر اساس موضوع جست‌وجو و انتخاب کنید.</p>
      <div class="psy-search"><span aria-hidden="true">🔍</span><input aria-label="جستجوی آزمون" placeholder="نام آزمون یا موضوع را جست‌وجو کنید..." value="${state.searchQuery.replace(/&/g,'&amp;').replace(/"/g,'&quot;').replace(/</g,'&lt;')}" oninput="updateHomeSearch(this)"></div>
    </div>
  </section>
  <section class="mt-8 mb-8">
    <div class="psy-section-head"><div><h2>دسته‌بندی آزمون‌ها</h2><p>موضوع مورد علاقه‌تان را انتخاب کنید</p></div><button class="psy-all" onclick="state.category='همه';state.searchQuery='';render();document.getElementById('psy-tests').scrollIntoView({behavior:'smooth'})">همه آزمون‌ها ←</button></div>
    <div class="psy-categories">${cats.map(c=>`<button class="psy-category ${state.category===c?'selected':''}" onclick="state.category='${c}';state.searchQuery='';render();document.getElementById('psy-tests').scrollIntoView({behavior:'smooth'})"><span class="psy-cat-icon ${CATS[c].light}">${icons[c]}</span><strong>${c}</strong><small>${TESTS.filter(t=>t.category===c).length} آزمون</small></button>`).join('')}</div>
  </section>
  <section id="psy-tests" class="mt-8">
    <div class="psy-section-head"><div><h2>${state.category==='همه'?'آزمون‌های روانشناسی': 'آزمون‌های '+state.category}</h2><p>${filtered.length} آزمون در فهرست</p></div>${state.category!=='همه'?`<button class="psy-all" onclick="state.category='همه';render()">نمایش همه</button>`:''}</div>
    <div class="psy-tests">${filtered.map(t=>{const info=CATS[t.category];return `<button class="psy-test card-hover" onclick="go('intro','${t.id}')"><div class="psy-test-top ${info.light}"><span>${t.emoji}</span><small>${t.category}</small></div><div class="psy-test-body"><h3>${t.title}</h3><p>${t.description}</p><div class="psy-meta"><span>❓ ${t.questions.length} سؤال</span><span>⏱ ${t.duration} دقیقه</span></div><span class="psy-start">مشاهده آزمون ←</span></div></button>`}).join('')}</div>
    ${filtered.length?'':'<p class="text-center py-10">آزمونی پیدا نشد.</p>'}
  </section>
  <div class="psy-note">${paid?'دسترسی کامل شما فعال است.':`دسترسی به نتایج همه آزمون‌ها با یک پرداخت ${PAYMENT.amountText}`}</div>
  <p class="psy-disclaimer">این آزمون‌ها برای خودشناسی هستند و جایگزین تشخیص یا مشاوره تخصصی نیستند.</p>`;
}
function updateHomeSearch(el){
  const pos=el.selectionStart; state.searchQuery=el.value; render();
  const input=document.querySelector('.psy-search input'); if(input){input.focus();input.setSelectionRange(pos,pos);}
}

function renderIntro(){
  const t=TESTS.find(x=>x.id===state.testId);
  if(!t)return '<div class="text-center py-12">تست پیدا نشد.</div>';
  const info=CATS[t.category];
  const paid=isPaid();
  const hasResult=localStorage.getItem('psy-result-'+t.id);
  return `
  <div class="max-w-2xl mx-auto fade-in">
    <button onclick="go('home')" class="text-sm text-slate-500 hover:text-blue-600 mb-4 inline-flex items-center gap-1">→ بازگشت به لیست تست‌ها</button>
    <div class="rounded-3xl bg-white border border-slate-200 overflow-hidden shadow-xl">
      <div class="bg-gradient-to-l ${info.grad} p-6 md:p-8 text-white text-center">
        <div class="text-6xl mb-3 float">${t.emoji}</div>
        <span class="inline-block text-xs px-3 py-1 rounded-full bg-white/25 font-semibold mb-3">${t.category}</span>
        <h1 class="text-2xl md:text-3xl font-extrabold">${t.title}</h1>
      </div>
      <div class="p-6 md:p-8">
        <p class="text-slate-600 leading-relaxed mb-6 text-center">${t.description}</p>
        <div class="grid grid-cols-2 gap-4 mb-6">
          <div class="p-4 rounded-2xl ${info.light} text-center border ${info.border}">
            <div class="text-3xl font-extrabold ${info.text}">${t.questions.length}</div>
            <div class="text-xs text-slate-600 mt-1">تعداد سوالات</div>
          </div>
          <div class="p-4 rounded-2xl ${info.light} text-center border ${info.border}">
            <div class="text-3xl font-extrabold ${info.text}">~${t.duration}</div>
            <div class="text-xs text-slate-600 mt-1">دقیقه</div>
          </div>
        </div>
        ${!paid ? `<div class="p-4 rounded-2xl bg-amber-50 border border-amber-200 text-sm text-amber-800 mb-4 leading-relaxed">
          <div class="font-bold mb-1">💰 توجه:</div>
          <div>پس از اتمام تست، برای مشاهده نتیجه نیاز به پرداخت <strong>یکباره ${PAYMENT.amountText}</strong> دارید. با همین یک پرداخت، همه ${TESTS.length} تست برای همیشه باز می‌شوند.</div>
        </div>` : ''}
        <div class="p-4 rounded-2xl bg-blue-50 border border-blue-200 text-sm text-blue-800 mb-6 leading-relaxed">
          <strong>💡 راهنما:</strong> به هر سوال صادقانه پاسخ دهید. پاسخ درست یا غلط وجود ندارد.
        </div>
        ${hasResult && paid ?
          `<button onclick="go('result','${t.id}')" class="w-full py-4 rounded-2xl bg-gradient-to-l from-emerald-500 to-teal-600 text-white font-bold text-lg hover:opacity-90 transition shadow-lg mb-3">📊 مشاهده نتیجه قبلی</button>
           <button onclick="go('quiz','${t.id}')" class="w-full py-3 rounded-2xl border-2 border-slate-200 font-semibold hover:bg-slate-50 transition">🔄 انجام دوباره</button>`
          : `<button onclick="go('quiz','${t.id}')" class="w-full py-4 rounded-2xl bg-gradient-to-l ${info.grad} text-white font-bold text-lg hover:opacity-90 transition shadow-lg glow">▶ شروع تست</button>`}
      </div>
    </div>
  </div>
  `;
}

function renderQuiz(){
  const t=TESTS.find(x=>x.id===state.testId);
  if(!t)return '<div class="text-center py-12">تست پیدا نشد.</div>';
  const info=CATS[t.category];
  const q=t.questions[state.questionIndex];
  const total=t.questions.length;
  const cur=state.questionIndex+1;
  const pct=(cur/total)*100;
  const selected=state.answers[q.id];
  const answered=selected!==undefined;
  const radius=42;
  const circumference=2*Math.PI*radius;
  const offset=circumference-(pct/100)*circumference;
  return `
  <div class="max-w-2xl mx-auto fade-in">
    <div class="flex items-center justify-between mb-4">
      <button onclick="confirmExit()" class="text-sm text-slate-500 hover:text-blue-600 inline-flex items-center gap-1">← خروج</button>
      <div class="text-xs md:text-sm text-slate-600 truncate max-w-[60%]">${t.emoji} ${t.title}</div>
    </div>
    <div class="flex items-center gap-4 mb-4 p-4 rounded-2xl bg-white border border-slate-200 shadow-sm">
      <div class="relative w-20 h-20 flex-shrink-0">
        <svg class="w-full h-full ring-progress" viewBox="0 0 100 100">
          <circle cx="50" cy="50" r="${radius}" fill="none" stroke="#e2e8f0" stroke-width="8"/>
          <circle cx="50" cy="50" r="${radius}" fill="none" stroke-width="8" stroke-dasharray="${circumference}" stroke-dashoffset="${offset}" stroke-linecap="round" class="transition-all duration-500" style="stroke:url(#g)"/>
          <defs><linearGradient id="g" x1="0%" y1="0%" x2="100%" y2="100%"><stop offset="0%" stop-color="#3b82f6"/><stop offset="100%" stop-color="#8b5cf6"/></linearGradient></defs>
        </svg>
        <div class="absolute inset-0 flex items-center justify-center"><div class="text-lg font-extrabold text-blue-600">${Math.round(pct)}%</div></div>
      </div>
      <div class="flex-1">
        <div class="text-sm font-semibold text-slate-700 mb-1">سوال ${cur} از ${total}</div>
        <div class="text-xs text-slate-500">به هر سوال با دقت پاسخ دهید</div>
        <div class="mt-2 h-1.5 rounded-full bg-slate-100 overflow-hidden"><div class="h-full bg-gradient-to-l ${info.grad} bar-fill" style="width:${pct}%"></div></div>
      </div>
    </div>
    <div class="p-6 md:p-8 rounded-3xl bg-white border border-slate-200 shadow-lg scale-in">
      <div class="inline-block px-3 py-1 rounded-full ${info.light} ${info.text} text-xs font-semibold mb-3">سوال ${cur}</div>
      <h2 class="text-lg md:text-xl font-bold mb-6 leading-relaxed">${q.text}</h2>
      <div class="space-y-2.5">
        ${q.options.map((opt,i)=>`<label class="flex items-center gap-3 p-3.5 md:p-4 rounded-xl border-2 cursor-pointer transition ${selected===i?'border-blue-500 bg-blue-50 shadow-md':'border-slate-200 hover:border-blue-300 hover:bg-slate-50'}">
          <input type="radio" name="q_${q.id}" ${selected===i?'checked':''} onchange="selectOption(${i})" class="w-4 h-4 accent-blue-600">
          <span class="text-sm md:text-base">${opt.text}</span>
        </label>`).join('')}
      </div>
    </div>
    <div class="flex justify-between mt-6 gap-3">
      <button onclick="prevQuestion()" ${state.questionIndex===0?'disabled':''} class="px-5 py-3 rounded-xl border-2 border-slate-200 font-semibold disabled:opacity-40 disabled:cursor-not-allowed hover:bg-slate-50 transition">→ قبلی</button>
      <button onclick="nextQuestion()" ${!answered?'disabled':''} class="flex-1 px-6 py-3 rounded-xl bg-gradient-to-l ${info.grad} text-white font-bold disabled:opacity-40 disabled:cursor-not-allowed hover:opacity-90 transition shadow-lg">${cur===total?'پایان تست 🎯':'بعدی ←'}</button>
    </div>
  </div>
  `;
}

function selectOption(i){
  const t=TESTS.find(x=>x.id===state.testId);
  const q=t.questions[state.questionIndex];
  state.answers[q.id]=i;render();
}
function nextQuestion(){
  const t=TESTS.find(x=>x.id===state.testId);
  if(state.questionIndex<t.questions.length-1){state.questionIndex++;render();}
  else finishQuiz();
}
function prevQuestion(){if(state.questionIndex>0){state.questionIndex--;render();}}
function confirmExit(){if(Object.keys(state.answers).length===0||confirm('آیا می‌خواهید از تست خارج شوید؟'))go('home');}

function finishQuiz(){
  const t=TESTS.find(x=>x.id===state.testId);
  const result=calculateResult(t,state.answers);
  localStorage.setItem('psy-result-'+t.id,JSON.stringify(result));
  localStorage.setItem('psy-last-result-test',t.id);
  state.result=result;
  state.view=isPaid()?'result':'payment';
  window.scrollTo(0,0);render();
}

function renderPayment(){
  const t=TESTS.find(x=>x.id===state.testId);
  if(!t)return '<div class="text-center py-12">تست پیدا نشد.</div>';
  const savedName=localStorage.getItem('psy-user-name')||'';
  const savedCard4=localStorage.getItem('psy-card4')||'';
  return `
  <div class="max-w-2xl mx-auto fade-in">
    <div class="rounded-3xl bg-white border border-slate-200 overflow-hidden shadow-2xl">
      <div class="bg-gradient-to-l from-emerald-500 via-teal-500 to-cyan-600 p-6 text-white text-center relative overflow-hidden">
        <div class="absolute inset-0 shimmer opacity-20 pointer-events-none"></div>
        <div class="relative">
          <div class="text-5xl mb-2">🎉</div>
          <h1 class="text-xl font-extrabold">پرداخت یکباره برای دسترسی کامل</h1>
          <p class="text-sm opacity-90 mt-1">فقط یک بار پرداخت — همه ${TESTS.length} تست برای همیشه باز</p>
        </div>
      </div>
      <div class="p-5 md:p-8 space-y-6">
        <div class="p-4 rounded-2xl bg-emerald-50 border-2 border-emerald-200">
          <div class="font-bold text-emerald-800 mb-2">✅ با پرداخت ${PAYMENT.amountText} چه چیزی دریافت می‌کنید؟</div>
          <ul class="text-sm text-emerald-700 space-y-1">
            <li>✓ دسترسی کامل به همه ${TESTS.length} تست روانشناسی</li>
            <li>✓ مشاهده نتیجه همه تست‌ها بدون پرداخت مجدد</li>
            <li>✓ دسترسی دائمی روی همین دستگاه</li>
          </ul>
        </div>
        <div>
          <div class="flex items-center gap-2 mb-3">
            <span class="flex items-center justify-center w-8 h-8 rounded-full bg-blue-100 text-blue-700 font-bold">۱</span>
            <h2 class="font-bold text-lg">مبلغ ${PAYMENT.amountText} را کارت‌به‌کارت کنید</h2>
          </div>
          <div class="p-4 rounded-2xl bg-slate-900 text-white">
            <div class="text-xs opacity-70 mb-2 text-center">شماره کارت ${PAYMENT.bankName}</div>
            <div class="text-2xl md:text-3xl font-extrabold tracking-wider text-center mb-2" style="direction:ltr;font-family:ui-monospace,monospace">${PAYMENT.cardNumber}</div>
            <div class="text-center text-sm opacity-90 mb-3">به نام <strong>${PAYMENT.cardHolder}</strong></div>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="copyCard()" class="py-2.5 rounded-xl bg-white text-slate-900 font-bold text-sm hover:bg-slate-100">📋 کپی کارت</button>
              <button onclick="copyAmount()" class="py-2.5 rounded-xl bg-white/15 text-white font-bold text-sm border border-white/30 hover:bg-white/25">💰 کپی مبلغ</button>
            </div>
          </div>
        </div>
        <div>
          <div class="flex items-center gap-2 mb-3">
            <span class="flex items-center justify-center w-8 h-8 rounded-full bg-purple-100 text-purple-700 font-bold">۲</span>
            <h2 class="font-bold text-lg">اطلاعات پرداخت خود را وارد کنید</h2>
          </div>
          <div class="space-y-3">
            <input id="user-name" type="text" placeholder="نام و نام خانوادگی" value="${savedName}" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:outline-none focus:ring-2 focus:ring-purple-500 text-center">
            <input id="card-last4" type="text" inputmode="numeric" maxlength="4" placeholder="۴ رقم آخر شماره کارت" value="${savedCard4}" oninput="this.value=this.value.replace(/[^0-9]/g,'')" class="w-full px-4 py-3 rounded-xl border-2 border-slate-200 focus:outline-none focus:ring-2 focus:ring-purple-500 text-center font-bold text-xl tracking-widest" style="direction:ltr;font-family:ui-monospace,monospace">
          </div>
        </div>
        <div>
          <div class="flex items-center gap-2 mb-3">
            <span class="flex items-center justify-center w-8 h-8 rounded-full bg-emerald-100 text-emerald-700 font-bold">۳</span>
            <h2 class="font-bold text-lg">ارسال و انتظار برای تایید</h2>
          </div>
          <p class="text-sm text-slate-600 mb-3">روی دکمه زیر بزنید تا پیام به واتساپ ما ارسال شود. بعد از تایید، نتیجه به صورت <strong>خودکار</strong> باز می‌شود:</p>
          <button onclick="submitPayment()" class="w-full py-4 rounded-xl bg-gradient-to-l from-emerald-500 to-green-600 text-white font-bold text-lg hover:opacity-90 shadow-lg flex items-center justify-center gap-2">💬 ارسال و انتظار تایید</button>
        </div>
        <div class="p-4 rounded-2xl bg-slate-100 border border-slate-200 text-xs text-slate-600 leading-relaxed">⏱️ <strong>چقدر طول می‌کشد؟</strong> معمولاً کمتر از ۵ دقیقه پس از ارسال پیام، تایید انجام می‌شود.</div>
        <button onclick="go('home')" class="w-full py-2 text-sm text-slate-500 hover:text-slate-700">🔙 بازگشت به خانه</button>
      </div>
    </div>
  </div>
  `;
}

function submitPayment(){
  if(!window._fb){alert('اتصال به سرور برقرار نیست');return;}
  const name=document.getElementById('user-name')?.value.trim()||'';
  const card4=document.getElementById('card-last4')?.value.trim().replace(/[^0-9]/g,'')||'';
  if(!name){alert('لطفاً نام و نام خانوادگی را وارد کنید');return;}
  if(card4.length!==4){alert('لطفاً ۴ رقم آخر کارت را وارد کنید');return;}
  localStorage.setItem('psy-user-name', name);
  localStorage.setItem('psy-card4', card4);

  const sid=generateSessionId();
  const t=TESTS.find(x=>x.id===state.testId);
  const {set,db,ref}=window._fb;

  set(ref(db,'payments/'+sid),{
    name, card4,
    testId: state.testId,
    testTitle: t?t.title:'',
    status: 'pending',
    createdAt: Date.now()
  }).then(()=>{
    localStorage.setItem('psy-session', sid);
    localStorage.setItem('psy-session-test', state.testId);

    const msg=`سلام 👋\nپرداخت تست روانشناسی انجام شد ✅\n─────────────\n👤 نام: ${name}\n💳 ۴ رقم آخر کارت: ${card4}\n💰 مبلغ: ${PAYMENT.amountText}\n📝 تست: ${t?t.title:''}\n🆔 کد پیگیری: ${sid}\n📅 زمان: ${new Date().toLocaleString('fa-IR')}\n─────────────\nلطفاً پرداخت را بررسی و در پنل تایید کنید تا نتیجه برایم باز شود 🙏`;

    const url=`https://wa.me/${PAYMENT.whatsappNumber}?text=${encodeURIComponent(msg)}`;
    window.open(url,'_blank');

    state.view='waiting';
    window.scrollTo(0,0);render();
    listenForApproval(sid);
  }).catch(err=>{
    alert('خطا در ارتباط با سرور:\n'+err.message);
  });
}

function listenForApproval(sid){
  if(!window._fb)return;
  const {onValue,db,ref}=window._fb;
  onValue(ref(db,'payments/'+sid+'/status'),(snap)=>{
    if(snap.val()==='approved'){
      localStorage.setItem('psy-global-paid','1');
      const testId=localStorage.getItem('psy-session-test')||state.testId;
      localStorage.removeItem('psy-session');
      localStorage.removeItem('psy-session-test');
      state.testId=testId;
      go('result',testId);
    }
  });
}

function renderWaiting(){
  const sid=localStorage.getItem('psy-session');
  const t=TESTS.find(x=>x.id===state.testId);
  return `
  <div class="max-w-2xl mx-auto fade-in">
    <div class="rounded-3xl bg-white border border-slate-200 overflow-hidden shadow-2xl">
      <div class="bg-gradient-to-l from-amber-500 to-orange-600 p-6 text-white text-center">
        <div class="text-5xl mb-2">⏳</div>
        <h1 class="text-xl font-extrabold">در انتظار تایید پرداخت</h1>
        <p class="text-sm opacity-90 mt-1">پس از تایید، نتیجه <strong>خودکار</strong> باز می‌شود</p>
      </div>
      <div class="p-6 space-y-5">
        <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
          <div class="text-sm text-slate-600 mb-1">تست:</div>
          <div class="font-bold">${t ? t.emoji+' '+t.title : 'نامشخص'}</div>
        </div>
        <div class="p-4 rounded-2xl bg-blue-50 border border-blue-200 text-sm text-blue-800 leading-relaxed">
          <strong>ℹ️ وضعیت:</strong> پیام شما ارسال شده است. هر زمان که ادمین پرداخت را تایید کند، این صفحه به صورت <strong>خودکار</strong> به نتیجه می‌رود.
          <br><br>
          <strong>این صفحه را باز نگه دارید.</strong>
        </div>
        <div class="flex items-center justify-center gap-3 py-4">
          <div class="w-3 h-3 rounded-full bg-amber-500 pulse-dot"></div>
          <div class="w-3 h-3 rounded-full bg-amber-500 pulse-dot" style="animation-delay:.2s"></div>
          <div class="w-3 h-3 rounded-full bg-amber-500 pulse-dot" style="animation-delay:.4s"></div>
        </div>
        <div class="p-3 rounded-xl bg-slate-100 border border-slate-200 text-xs text-slate-600 text-center">
          کد پیگیری: <span class="font-mono font-bold" style="direction:ltr">${sid||'-'}</span>
        </div>
        <button onclick="cancelPending()" class="w-full py-2 text-sm text-slate-500 hover:text-rose-600">🔙 لغو و بازگشت</button>
      </div>
    </div>
  </div>
  `;
}

function cancelPending(){
  if(!confirm('آیا مطمئنید؟ این پرداخت لغو می‌شود.'))return;
  localStorage.removeItem('psy-session');
  localStorage.removeItem('psy-session-test');
  go('home');
}

function copyCard(){const raw=(PAYMENT.cardNumber||'').replace(/[^0-9]/g,'');copyText(raw,'شماره کارت');}
function copyAmount(){copyText(String(PAYMENT.amount),'مبلغ');}
function copyText(text,label){
  const done=()=>alert(label+' کپی شد ✅');
  const fallback=()=>{
    const ta=document.createElement('textarea');
    ta.value=text;ta.style.position='fixed';ta.style.opacity='0';
    document.body.appendChild(ta);ta.focus();ta.select();
    try{document.execCommand('copy');done();}catch(e){alert('کپی نشد: '+text);}
    document.body.removeChild(ta);
  };
  if(navigator.clipboard&&window.isSecureContext){navigator.clipboard.writeText(text).then(done).catch(fallback);}
  else fallback();
}

// ═══════════════════════════════════════════════════════════
// 🔐 پنل ادمین
// ═══════════════════════════════════════════════════════════
function showAdminPanel(){
  const app=document.getElementById('app');
  let pwd=sessionStorage.getItem('psy-admin-pwd');
  if(!pwd){
    pwd=prompt('🔐 رمز ادمین را وارد کنید:');
    if(!pwd){app.innerHTML='<div class="text-center py-12 text-slate-500">لغو شد</div>';return;}
    sessionStorage.setItem('psy-admin-pwd',pwd);
  }
  if(pwd!==ADMIN_PASSWORD){
    sessionStorage.removeItem('psy-admin-pwd');
    app.innerHTML=`<div class="text-center py-12">
      <div class="text-rose-600 font-bold text-lg mb-3">❌ رمز اشتباه است</div>
      <button onclick="sessionStorage.removeItem('psy-admin-pwd');showAdminPanel()" class="px-4 py-2 rounded-lg bg-blue-600 text-white">تلاش دوباره</button>
    </div>`;
    return;
  }
  renderAdminList();
}

window.showAdminPanel = showAdminPanel;

function renderAdminList(){
  const app=document.getElementById('app');
  app.innerHTML='<div class="text-center py-12 text-slate-500">در حال بارگذاری...</div>';
  if(!window._fb){app.innerHTML='<div class="text-center py-12 text-rose-600">خطا در اتصال</div>';return;}

  const {get,db,ref,query,orderByChild}=window._fb;
  const q=query(ref(db,'payments'),orderByChild('createdAt'));
  get(q).then(snap=>{
    const payments=[];
    snap.forEach(c=>payments.push({id:c.key,...c.val()}));
    payments.reverse();
    const pending=payments.filter(p=>p.status==='pending');
    const approved=payments.filter(p=>p.status==='approved');

    app.innerHTML=`
    <div class="max-w-4xl mx-auto space-y-5 fade-in">
      <div class="p-6 rounded-3xl bg-gradient-to-l from-blue-500 to-indigo-600 text-white text-center shadow-xl">
        <div class="text-4xl mb-2">🔐</div>
        <h1 class="text-2xl font-extrabold">پنل ادمین</h1>
        <div class="grid grid-cols-3 gap-3 mt-4">
          <div class="p-3 bg-white/15 rounded-xl"><div class="text-2xl font-bold">${payments.length}</div><div class="text-xs">کل</div></div>
          <div class="p-3 bg-white/15 rounded-xl"><div class="text-2xl font-bold">${pending.length}</div><div class="text-xs">در انتظار</div></div>
          <div class="p-3 bg-white/15 rounded-xl"><div class="text-2xl font-bold">${approved.length}</div><div class="text-xs">تایید شده</div></div>
        </div>
      </div>
      <div class="flex gap-2 flex-wrap">
        <button onclick="renderAdminList()" class="px-4 py-2 rounded-xl bg-white border border-slate-200 hover:bg-slate-50 font-semibold">🔄 بازخوانی</button>
        <button onclick="adminLogout()" class="px-4 py-2 rounded-xl bg-rose-50 border border-rose-200 hover:bg-rose-100 font-semibold text-rose-700">🚪 خروج</button>
      </div>
      ${pending.length>0?`
      <div class="p-5 rounded-3xl bg-white border border-slate-200 shadow-lg">
        <h2 class="font-extrabold text-lg mb-4">⏳ در انتظار تایید (${pending.length})</h2>
        <div class="space-y-3">${pending.map(p=>renderPaymentCard(p,'pending')).join('')}</div>
      </div>`:''}
      ${approved.length>0?`
      <div class="p-5 rounded-3xl bg-white border border-slate-200 shadow-lg">
        <h2 class="font-extrabold text-lg mb-4">✅ تایید شده (${approved.length})</h2>
        <div class="space-y-3">${approved.slice(0,30).map(p=>renderPaymentCard(p,'approved')).join('')}</div>
      </div>`:''}
      ${payments.length===0?'<div class="text-center py-12 text-slate-500">هنوز پرداختی ثبت نشده</div>':''}
    </div>
    `;
  }).catch(err=>{
    app.innerHTML='<div class="text-center py-12 text-rose-600">خطا: '+err.message+'</div>';
  });
}

window.renderAdminList = renderAdminList;

function renderPaymentCard(p,status){
  const date=new Date(p.createdAt).toLocaleString('fa-IR');
  const isPending=status==='pending';
  return `
  <div class="p-4 rounded-2xl ${isPending?'bg-amber-50 border-2 border-amber-200':'bg-emerald-50 border border-emerald-200'}">
    <div class="grid grid-cols-2 gap-2 text-sm mb-3">
      <div><span class="text-slate-500">👤 نام:</span> <strong>${p.name}</strong></div>
      <div><span class="text-slate-500">💳 ۴ رقم:</span> <strong class="font-mono text-lg" style="direction:ltr">${p.card4}</strong></div>
      <div><span class="text-slate-500">📝 تست:</span> <strong>${p.testTitle||'-'}</strong></div>
      <div><span class="text-slate-500">📅 زمان:</span> <strong>${date}</strong></div>
    </div>
    ${isPending?`
    <button onclick="approvePayment('${p.id}')" class="w-full py-3 rounded-xl bg-gradient-to-l from-emerald-500 to-teal-600 text-white font-bold shadow-md hover:opacity-90">✅ تایید پرداخت</button>
    `:`
    <div class="text-center text-emerald-700 font-bold text-sm py-1">✅ تایید شده در ${new Date(p.approvedAt).toLocaleString('fa-IR')}</div>
    `}
  </div>
  `;
}

window.approvePayment=function(sid){
  if(!confirm('آیا مطمئنید پرداخت این کاربر را تایید می‌کنید؟\nکاربر به صورت خودکار نتیجه را می‌بیند.'))return;
  if(!window._fb){alert('اتصال برقرار نیست');return;}
  const {update,db,ref}=window._fb;
  update(ref(db,'payments/'+sid),{status:'approved',approvedAt:Date.now()})
    .then(()=>{renderAdminList();})
    .catch(err=>{alert('خطا: '+err.message);});
};

function adminLogout(){
  sessionStorage.removeItem('psy-admin-pwd');
  window.location.href=window.location.pathname;
}
window.adminLogout = adminLogout;

// ═══════════════════════════════════════════════════════════
function calculateResult(test,answers){
  const sums={},counts={};
  test.dimensions.forEach(d=>{sums[d.id]=0;counts[d.id]=0;});
  test.questions.forEach(q=>{
    const a=answers[q.id];
    if(a===undefined)return;
    let score=q.options[a].score;
    if(q.reverse)score=6-score;
    sums[q.dimension]+=score;counts[q.dimension]++;
  });
  const dimensions={};
  test.dimensions.forEach(d=>{dimensions[d.id]=counts[d.id]>0?+(sums[d.id]/counts[d.id]).toFixed(2):0;});
  let overall=0;
  Object.values(dimensions).forEach(v=>overall+=v);
  overall=+(overall/test.dimensions.length).toFixed(2);
  const analyses=test.dimensions.map(d=>{
    const avg=dimensions[d.id];
    const interp=d.interpretations.find(i=>avg>=i.min&&avg<i.max)||d.interpretations[d.interpretations.length-1];
    return{id:d.id,label:d.label,score:avg,text:interp.text,strengths:interp.strengths||[],challenges:interp.challenges||[]};
  });
  let typeCode=null;
  if(test.id==='mbti'){typeCode=(dimensions.EI>=3?'E':'I')+(dimensions.SN>=3?'N':'S')+(dimensions.TF>=3?'T':'F')+(dimensions.JP>=3?'J':'P');}
  if(test.id==='holland'){const sorted=[...test.dimensions].sort((a,b)=>dimensions[b.id]-dimensions[a.id]);typeCode=sorted.slice(0,3).map(d=>d.label.split('(')[1].replace(')','')).join('');}
  return{overall,dimensions,analyses,typeCode,date:new Date().toISOString()};
}

function renderResult(){
  const t=TESTS.find(x=>x.id===state.testId);
  if(!t)return '<div class="text-center py-12">تست پیدا نشد.</div>';
  if(!state.result)return `<div class="text-center py-12">نتیجه‌ای یافت نشد. <button onclick="go('quiz','${t.id}')" class="text-blue-600 font-semibold">شروع تست</button></div>`;
  const r=state.result;
  const info=CATS[t.category];
  const date=new Date(r.date).toLocaleDateString('fa-IR');
  return `
  <div class="max-w-3xl mx-auto space-y-5 fade-in">
    <div class="p-8 rounded-3xl bg-gradient-to-br ${info.grad} text-white text-center shadow-2xl relative overflow-hidden unlock">
      <div class="absolute inset-0 shimmer opacity-20 pointer-events-none"></div>
      <div class="relative">
        <div class="inline-block px-3 py-1 rounded-full bg-white/25 text-xs font-bold mb-3">✅ پرداخت تایید شد</div>
        <div class="text-6xl mb-3 float">${t.emoji}</div>
        <div class="text-sm opacity-90 mb-2">${t.title}</div>
        ${r.typeCode?`<div class="inline-block px-8 py-3 rounded-2xl bg-white/25 backdrop-blur font-extrabold text-4xl md:text-5xl mb-3 shadow-lg">${r.typeCode}</div>`:`<div class="text-6xl md:text-7xl font-extrabold mb-2">${r.overall}</div>`}
        <div class="text-sm opacity-90">${r.typeCode?`امتیاز کلی: ${r.overall} از ۵`:'امتیاز کلی از ۵'}</div>
        <div class="text-xs opacity-75 mt-3">📅 ${date}</div>
      </div>
    </div>
    <div class="p-6 md:p-8 rounded-3xl bg-white border border-slate-200 shadow-lg">
      <h2 class="text-lg font-extrabold mb-5 flex items-center gap-2">📊 نمودار ابعاد</h2>
      <div class="space-y-5">
        ${t.dimensions.map((d,idx)=>{
          const v=r.dimensions[d.id]||0;
          const pct=(v/5)*100;
          const barColors=['from-blue-500 to-indigo-500','from-purple-500 to-pink-500','from-emerald-500 to-teal-500','from-rose-500 to-pink-500','from-amber-500 to-orange-500','from-cyan-500 to-blue-500'];
          const color=barColors[idx%barColors.length];
          return `<div>
            <div class="flex justify-between text-sm mb-1.5"><span class="font-semibold text-slate-700">${d.label}</span><span class="font-bold ${info.text}">${v} / 5</span></div>
            <div class="h-3.5 rounded-full bg-slate-100 overflow-hidden shadow-inner"><div class="h-full bg-gradient-to-l ${color} bar-fill" style="width:${pct}%"></div></div>
          </div>`;
        }).join('')}
      </div>
    </div>
    ${r.analyses.map((a,idx)=>{
      const barColors=['border-blue-500','border-purple-500','border-emerald-500','border-rose-500','border-amber-500','border-cyan-500'];
      const bc=barColors[idx%barColors.length];
      return `<div class="p-6 md:p-8 rounded-3xl bg-white border border-slate-200 shadow-lg border-r-4 ${bc}">
        <div class="flex items-center justify-between mb-4 flex-wrap gap-2">
          <h3 class="text-lg font-extrabold">${a.label}</h3>
          <span class="px-3 py-1 rounded-full bg-gradient-to-l ${info.grad} text-white text-sm font-bold shadow">امتیاز: ${a.score}</span>
        </div>
        <p class="text-slate-700 leading-relaxed mb-4">${a.text}</p>
        <div class="grid md:grid-cols-2 gap-3">
          ${a.strengths.length>0?`<div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200"><div class="font-bold text-emerald-700 mb-2 text-sm">✅ نقاط قوت</div><ul class="text-sm space-y-1 text-slate-700">${a.strengths.map(s=>`<li>• ${s}</li>`).join('')}</ul></div>`:''}
          ${a.challenges.length>0?`<div class="p-4 rounded-2xl bg-amber-50 border border-amber-200"><div class="font-bold text-amber-700 mb-2 text-sm">⚠️ چالش‌ها</div><ul class="text-sm space-y-1 text-slate-700">${a.challenges.map(c=>`<li>• ${c}</li>`).join('')}</ul></div>`:''}
        </div>
      </div>`;
    }).join('')}
    ${t.suggestions&&t.suggestions.length>0?`<div class="p-6 md:p-8 rounded-3xl bg-gradient-to-br from-amber-50 to-orange-50 border border-amber-200 shadow-lg">
      <h2 class="text-lg font-extrabold mb-4">💡 پیشنهادهای عملی</h2>
      <ul class="space-y-2.5">${t.suggestions.map(s=>`<li class="flex gap-2 text-slate-700 leading-relaxed text-sm md:text-base"><span class="text-amber-600 font-bold">◀</span> ${s}</li>`).join('')}</ul>
    </div>`:''}
    <div class="p-4 rounded-2xl bg-slate-100 border border-slate-200 text-xs md:text-sm text-slate-600 flex gap-2"><span>ℹ️</span><span>این نتیجه صرفاً برای خودشناسی است و جایگزین مشاوره یا تشخیص تخصصی روانشناسی نیست.</span></div>
    <div class="flex flex-wrap gap-3 justify-center">
      <button onclick="go('quiz','${t.id}')" class="px-5 py-3 rounded-xl bg-gradient-to-l ${info.grad} text-white font-bold hover:opacity-90 shadow-lg inline-flex items-center gap-2">🔄 انجام دوباره</button>
      <button onclick="go('home')" class="px-5 py-3 rounded-xl border-2 border-slate-200 hover:bg-slate-50 font-semibold inline-flex items-center gap-2">🏠 تست‌های دیگر</button>
      <button onclick="shareResult('${t.id}')" class="px-5 py-3 rounded-xl border-2 border-slate-200 hover:bg-slate-50 font-semibold inline-flex items-center gap-2">📤 اشتراک‌گذاری</button>
    </div>
  </div>
  `;
}

function shareResult(id){
  const t=TESTS.find(x=>x.id===id);
  const r=state.result;
  const text=`نتیجه من در «${t.title}»: امتیاز کلی ${r.overall} از ۵${r.typeCode?' – '+r.typeCode:''}`;
  if(navigator.share){navigator.share({title:t.title,text}).catch(()=>{});}
  else if(navigator.clipboard){navigator.clipboard.writeText(text).then(()=>alert('متن نتیجه کپی شد!'));}
}

function renderAbout(){
  return `
  <div class="max-w-2xl mx-auto fade-in">
    <h1 class="text-2xl md:text-3xl font-extrabold mb-4 gradient-text text-center">درباره روان‌سنج</h1>
    <div class="p-6 md:p-8 rounded-3xl bg-white border border-slate-200 shadow-lg space-y-4 text-slate-700 leading-relaxed">
      <div class="flex items-center justify-center mb-4 text-5xl float">🧠</div>
      <p>«روان‌سنج» یک وب‌اپلیکیشن برای خودشناسی است که <strong>${TESTS.length} تست معتبر</strong> روانشناسی را با بیش از <strong>${TESTS.reduce((s,t)=>s+t.questions.length,0)} سوال</strong> در اختیار شما قرار می‌دهد.</p>
      <p>هدف ما کمک به شماست تا با شناخت بهتر ابعاد شخصیتی، هیجانی و رفتاری خود، مسیر رشد و بهبود را هموارتر کنید.</p>
      <p>تمامی نتایج صرفاً جنبه خودشناسی دارند و جایگزین مشاوره یا تشخیص تخصصی روانشناسی نیستند.</p>
      <div class="p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-sm">💰 <strong>هزینه:</strong> پرداخت یکباره ${PAYMENT.amountText} — دسترسی کامل به همه تست‌ها برای همیشه.</div>
      <div class="p-4 rounded-2xl bg-blue-50 border border-blue-200 text-sm">🔒 <strong>حریم خصوصی:</strong> داده‌های شما فقط روی مرورگر خودتان ذخیره می‌شوند.</div>
    </div>
  </div>
  `;
}

// ═══════════════════════════════════════════════════════════
function bootApp(){
  if(!window._fb){setTimeout(bootApp,50);return;}

  const params=new URLSearchParams(window.location.search);
  if(params.has('admin')){
    showAdminPanel();
    return;
  }

  const sid=localStorage.getItem('psy-session');
  if(sid && !isPaid()){
    const {get,db,ref}=window._fb;
    get(ref(db,'payments/'+sid)).then(snap=>{
      if(!snap.exists()){
        localStorage.removeItem('psy-session');
        localStorage.removeItem('psy-session-test');
        render();
        return;
      }
      const data=snap.val();
      if(data.status==='approved'){
        localStorage.setItem('psy-global-paid','1');
        localStorage.removeItem('psy-session');
        localStorage.removeItem('psy-session-test');
        state.testId=data.testId;
        go('result',data.testId);
      } else {
        state.testId=data.testId;
        state.view='waiting';
        render();
        listenForApproval(sid);
      }
    }).catch(()=>render());
  } else {
    render();
  }
}

window._bootApp = bootApp;
bootApp();

window.go = go;
window.render = render;
window.selectOption = selectOption;
window.nextQuestion = nextQuestion;
window.prevQuestion = prevQuestion;
window.confirmExit = confirmExit;
window.copyCard = copyCard;
window.copyAmount = copyAmount;
window.submitPayment = submitPayment;
window.cancelPending = cancelPending;
window.shareResult = shareResult;
</script>
</body>
</html>
