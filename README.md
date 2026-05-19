import React, { useMemo, useState } from "react";
import { motion } from "framer-motion";
import {
  Activity,
  Brain,
  CheckCircle2,
  ClipboardCheck,
  Download,
  FileText,
  Globe2,
  GraduationCap,
  HeartPulse,
  Languages,
  Mic,
  PauseCircle,
  PlayCircle,
  RefreshCw,
  ShieldCheck,
  Stethoscope,
  Upload,
  UserRound,
  Waves,
} from "lucide-react";

const translations = {
  uz: {
    appSubtitle: "Yurak tovushlarini AI asosida tahlil qiluvchi 3 tilli mobil demo",
    record: "Yozib olish",
    upload: "Audio yuklash",
    history: "Tarix",
    student: "Student Mode",
    doctor: "Doctor Mode",
    chooseCase: "Demo holatni tanlang",
    signal: "Signal sifati",
    analysis: "AI tahlil natijasi",
    phonocardiogram: "Fonokardiogramma",
    diagnosis: "Ehtimoliy tashxis",
    confidence: "Ishonchlilik",
    recommendation: "Tavsiya",
    explain: "AI izohi",
    report: "Hisobot",
    export: "PDF hisobot",
    normal: "Normal yurak tovushlari",
    mitral: "Mitral yetishmovchilik",
    aortic: "Aortal stenoz",
    pda: "Ochiq arterial yo‘l / PDA",
    noise: "Shovqinli yozuv",
    normalRec: "Qo‘shimcha tekshiruv talab etilmaydi. Klinik shikoyatlar bo‘lsa shifokor ko‘rigi tavsiya etiladi.",
    mitralRec: "ECHO Doppler tekshiruvi va kardiolog ko‘rigi tavsiya etiladi.",
    aorticRec: "Aortal klapan bahosi uchun ECHO Doppler va kardiolog maslahati tavsiya etiladi.",
    pdaRec: "Tug‘ma yurak nuqsoni ehtimoli sabab pediatr-kardiolog va ECHO tekshiruvi tavsiya etiladi.",
    noiseRec: "Yozuv sifati past. Tinch muhitda auskultatsiyani qayta yozib oling.",
    s1s2: "S1/S2 segmentatsiya",
    murmur: "Shovqin tahlili",
    noMurmur: "Patologik shovqin aniqlanmadi",
    systolic: "Pansistolik shovqin",
    ejection: "Sistolik ejeksion shovqin",
    continuous: "Uzluksiz shovqin",
    invalid: "Tahlil uchun yetarli emas",
    studentHint: "Talaba tovushni eshitadi, grafikni ko‘radi va AI izohini tahlil qiladi.",
    doctorHint: "Shifokor uchun tezkor skrining, klinik qaror va ECHO tavsiyasi shakllanadi.",
    disclaimer: "Demo versiya klinik tashxis o‘rnini bosmaydi. Real mahsulot uchun ECHO bilan validatsiya qilingan dataset va sertifikatsiya talab qilinadi.",
    start: "Demo tahlilni boshlash",
    reset: "Qayta boshlash",
    language: "Til",
    patient: "Bemor ID",
    mode: "Rejim",
    learning: "O‘quv xulosasi",
    clinical: "Klinik xulosa",
  },
  ru: {
    appSubtitle: "Трёхъязычное мобильное демо для AI-анализа тонов сердца",
    record: "Запись",
    upload: "Загрузить аудио",
    history: "История",
    student: "Режим студента",
    doctor: "Режим врача",
    chooseCase: "Выберите демо-случай",
    signal: "Качество сигнала",
    analysis: "Результат AI-анализа",
    phonocardiogram: "Фонокардиограмма",
    diagnosis: "Предположительный диагноз",
    confidence: "Уверенность",
    recommendation: "Рекомендация",
    explain: "Объяснение AI",
    report: "Отчёт",
    export: "PDF отчёт",
    normal: "Нормальные тоны сердца",
    mitral: "Митральная недостаточность",
    aortic: "Аортальный стеноз",
    pda: "Открытый артериальный проток / PDA",
    noise: "Шумная запись",
    normalRec: "Дополнительное обследование не требуется. При наличии жалоб рекомендуется консультация врача.",
    mitralRec: "Рекомендуется ЭхоКГ с допплерографией и консультация кардиолога.",
    aorticRec: "Рекомендуется ЭхоКГ с допплерографией для оценки аортального клапана и консультация кардиолога.",
    pdaRec: "В связи с вероятностью врождённого порока сердца рекомендуется консультация детского кардиолога и ЭхоКГ.",
    noiseRec: "Качество записи низкое. Повторите запись в тихой обстановке.",
    s1s2: "Сегментация S1/S2",
    murmur: "Анализ шума",
    noMurmur: "Патологический шум не выявлен",
    systolic: "Пансистолический шум",
    ejection: "Систолический шум изгнания",
    continuous: "Непрерывный шум",
    invalid: "Недостаточно для анализа",
    studentHint: "Студент слушает звук, видит график и изучает объяснение AI.",
    doctorHint: "Для врача формируются быстрый скрининг, клиническая поддержка и рекомендация ЭхоКГ.",
    disclaimer: "Демо-версия не заменяет клинический диагноз. Для реального продукта нужны ЭхоКГ-валидированный датасет и сертификация.",
    start: "Начать демо-анализ",
    reset: "Начать заново",
    language: "Язык",
    patient: "ID пациента",
    mode: "Режим",
    learning: "Учебное заключение",
    clinical: "Клиническое заключение",
  },
  en: {
    appSubtitle: "A trilingual mobile demo for AI-based heart sound analysis",
    record: "Record",
    upload: "Upload audio",
    history: "History",
    student: "Student Mode",
    doctor: "Doctor Mode",
    chooseCase: "Choose demo case",
    signal: "Signal quality",
    analysis: "AI analysis result",
    phonocardiogram: "Phonocardiogram",
    diagnosis: "Probable diagnosis",
    confidence: "Confidence",
    recommendation: "Recommendation",
    explain: "AI explanation",
    report: "Report",
    export: "PDF report",
    normal: "Normal heart sounds",
    mitral: "Mitral regurgitation",
    aortic: "Aortic stenosis",
    pda: "Patent ductus arteriosus / PDA",
    noise: "Noisy recording",
    normalRec: "No additional examination is required. If symptoms persist, physician assessment is recommended.",
    mitralRec: "Doppler echocardiography and cardiology consultation are recommended.",
    aorticRec: "Doppler echocardiography for aortic valve assessment and cardiology consultation are recommended.",
    pdaRec: "Due to possible congenital heart disease, pediatric cardiology assessment and echocardiography are recommended.",
    noiseRec: "Recording quality is low. Please repeat auscultation in a quiet environment.",
    s1s2: "S1/S2 segmentation",
    murmur: "Murmur analysis",
    noMurmur: "No pathological murmur detected",
    systolic: "Pansystolic murmur",
    ejection: "Systolic ejection murmur",
    continuous: "Continuous murmur",
    invalid: "Insufficient for analysis",
    studentHint: "The student listens to the sound, sees the graph and studies the AI explanation.",
    doctorHint: "The physician receives rapid screening, clinical support and echocardiography recommendation.",
    disclaimer: "This demo does not replace clinical diagnosis. A real product requires an echo-validated dataset and certification.",
    start: "Start demo analysis",
    reset: "Restart",
    language: "Language",
    patient: "Patient ID",
    mode: "Mode",
    learning: "Learning conclusion",
    clinical: "Clinical conclusion",
  },
};

const cases = {
  normal: {
    key: "normal",
    quality: 96,
    confidence: 94,
    murmurKey: "noMurmur",
    diagnosisKey: "normal",
    recKey: "normalRec",
    color: "emerald",
    explain: {
      uz: "S1 va S2 ritmik, sistola va diastola oralig‘ida patologik shovqin aniqlanmadi. Signal sifati yuqori.",
      ru: "S1 и S2 ритмичны, патологический шум в систолу и диастолу не выявлен. Качество сигнала высокое.",
      en: "S1 and S2 are rhythmic; no pathological systolic or diastolic murmur was detected. Signal quality is high.",
    },
  },
  mitral: {
    key: "mitral",
    quality: 91,
    confidence: 87,
    murmurKey: "systolic",
    diagnosisKey: "mitral",
    recKey: "mitralRec",
    color: "amber",
    explain: {
      uz: "Cho‘qqi sohasida S1 dan S2 gacha davom etuvchi pansistolik shovqin aniqlanadi. Bu mitral yetishmovchilik ehtimolini oshiradi.",
      ru: "В области верхушки определяется пансистолический шум от S1 до S2, что повышает вероятность митральной недостаточности.",
      en: "A pansystolic murmur extending from S1 to S2 is detected at the apex, increasing the probability of mitral regurgitation.",
    },
  },
  aortic: {
    key: "aortic",
    quality: 89,
    confidence: 84,
    murmurKey: "ejection",
    diagnosisKey: "aortic",
    recKey: "aorticRec",
    color: "orange",
    explain: {
      uz: "Aorta nuqtasida sistolik crescendo-decrescendo tipidagi ejeksion shovqin qayd etiladi. Aortal stenoz ehtimoli mavjud.",
      ru: "В аортальной точке регистрируется систолический шум изгнания типа crescendo-decrescendo. Возможен аортальный стеноз.",
      en: "A systolic crescendo-decrescendo ejection murmur is recorded in the aortic area, suggesting possible aortic stenosis.",
    },
  },
  pda: {
    key: "pda",
    quality: 88,
    confidence: 82,
    murmurKey: "continuous",
    diagnosisKey: "pda",
    recKey: "pdaRec",
    color: "rose",
    explain: {
      uz: "Sistola va diastola davomida uzluksiz shovqin kuzatiladi. Bu PDA uchun xos auskultativ belgiga o‘xshaydi.",
      ru: "Непрерывный шум определяется в течение систолы и диастолы. Это напоминает аускультативный признак ОАП.",
      en: "A continuous murmur is detected throughout systole and diastole, resembling a typical auscultatory sign of PDA.",
    },
  },
  noise: {
    key: "noise",
    quality: 42,
    confidence: 38,
    murmurKey: "invalid",
    diagnosisKey: "noise",
    recKey: "noiseRec",
    color: "slate",
    explain: {
      uz: "Fon shovqini va kontakt artefaktlari ko‘p. AI ishonchli xulosa chiqarishi uchun yozuvni qayta olish kerak.",
      ru: "Выраженный фоновый шум и контактные артефакты. Для надёжного вывода AI необходимо повторить запись.",
      en: "Background noise and contact artifacts are high. The recording should be repeated for a reliable AI conclusion.",
    },
  },
};

function Waveform({ selectedCase, isAnalyzing }) {
  const values = useMemo(() => {
    const points = [];
    const cfg = cases[selectedCase];
    for (let i = 0; i < 160; i++) {
      const beat = i % 40;
      let amp = Math.sin(i * 0.32) * 6;
      if (beat === 8 || beat === 10) amp += 42;
      if (beat === 14) amp -= 22;
      if (beat === 25 || beat === 27) amp += 30;
      if (selectedCase === "mitral" && beat > 11 && beat < 26) amp += Math.sin(i * 1.4) * 15 + 8;
      if (selectedCase === "aortic" && beat > 12 && beat < 27) amp += Math.sin((beat - 12) / 15 * Math.PI) * 28;
      if (selectedCase === "pda") amp += Math.sin(i * 0.9) * 10 + (beat > 8 && beat < 35 ? 6 : 0);
      if (selectedCase === "noise") amp += Math.sin(i * 2.7) * 30 + (Math.random() - 0.5) * 25;
      points.push(amp);
    }
    return points;
  }, [selectedCase]);

  const path = values
    .map((v, i) => `${i === 0 ? "M" : "L"} ${(i / (values.length - 1)) * 1000} ${140 - v}`)
    .join(" ");

  return (
    <div className="relative overflow-hidden rounded-2xl border border-cyan-800/40 bg-slate-950 p-3 shadow-inner">
      <div className="absolute inset-0 opacity-20" style={{ backgroundImage: "linear-gradient(rgba(34,211,238,.25) 1px, transparent 1px), linear-gradient(90deg, rgba(34,211,238,.25) 1px, transparent 1px)", backgroundSize: "28px 28px" }} />
      <svg viewBox="0 0 1000 280" className="relative h-52 w-full">
        <defs>
          <linearGradient id="wave" x1="0" x2="1">
            <stop offset="0" stopColor="#22d3ee" />
            <stop offset="1" stopColor="#2dd4bf" />
          </linearGradient>
          <filter id="glow">
            <feGaussianBlur stdDeviation="3" result="coloredBlur" />
            <feMerge>
              <feMergeNode in="coloredBlur" />
              <feMergeNode in="SourceGraphic" />
            </feMerge>
          </filter>
        </defs>
        {[110, 150, 190].map((y) => (
          <line key={y} x1="0" y1={y} x2="1000" y2={y} stroke="#0e7490" strokeOpacity="0.25" />
        ))}
        <path d={path} fill="none" stroke="url(#wave)" strokeWidth="4" filter="url(#glow)" strokeLinecap="round" />
        {isAnalyzing && (
          <motion.rect
            initial={{ x: -140 }}
            animate={{ x: 1040 }}
            transition={{ duration: 2.2, repeat: Infinity, ease: "linear" }}
            y="0"
            width="130"
            height="280"
            fill="rgba(45,212,191,.20)"
          />
        )}
        {selectedCase !== "noise" && [8, 25, 48, 65, 88, 105, 128, 145].map((x, idx) => (
          <g key={idx} opacity="0.9">
            <line x1={(x / 160) * 1000} y1="26" x2={(x / 160) * 1000} y2="252" stroke="#38bdf8" strokeDasharray="6 8" strokeOpacity="0.35" />
            <text x={(x / 160) * 1000 - 16} y="22" fill="#bae6fd" fontSize="22" fontWeight="700">{idx % 2 === 0 ? "S1" : "S2"}</text>
          </g>
        ))}
      </svg>
    </div>
  );
}

function MetricCard({ icon: Icon, label, value, tone = "cyan" }) {
  const tones = {
    cyan: "from-cyan-500/20 to-blue-500/10 text-cyan-700 border-cyan-200",
    teal: "from-teal-500/20 to-emerald-500/10 text-teal-700 border-teal-200",
    amber: "from-amber-500/20 to-orange-500/10 text-amber-700 border-amber-200",
  };
  return (
    <div className={`rounded-2xl border bg-gradient-to-br p-4 ${tones[tone]} shadow-sm`}>
      <div className="mb-3 flex items-center gap-2">
        <Icon className="h-5 w-5" />
        <span className="text-sm font-semibold text-slate-600">{label}</span>
      </div>
      <div className="text-2xl font-black text-slate-900">{value}</div>
    </div>
  );
}

function Pipeline({ t, active }) {
  const items = [
    [ShieldCheck, t.signal],
    [Waves, "Noise filtering"],
    [Activity, t.s1s2],
    [HeartPulse, t.murmur],
    [Brain, "Diagnostic engine"],
    [ClipboardCheck, t.confidence],
  ];
  return (
    <div className="grid grid-cols-2 gap-3 md:grid-cols-6">
      {items.map(([Icon, label], index) => (
        <motion.div
          key={label}
          animate={active ? { y: [0, -5, 0], scale: [1, 1.02, 1] } : {}}
          transition={{ duration: 1.2, delay: index * 0.12, repeat: active ? Infinity : 0 }}
          className="rounded-2xl border border-slate-200 bg-white p-3 text-center shadow-sm"
        >
          <div className="mx-auto mb-2 flex h-10 w-10 items-center justify-center rounded-2xl bg-gradient-to-br from-cyan-500 to-teal-500 text-white">
            <Icon className="h-5 w-5" />
          </div>
          <div className="text-xs font-bold text-slate-700">{label}</div>
        </motion.div>
      ))}
    </div>
  );
}

export default function CardioSoundAIDemo() {
  const [lang, setLang] = useState("uz");
  const [mode, setMode] = useState("doctor");
  const [selectedCase, setSelectedCase] = useState("normal");
  const [isAnalyzing, setIsAnalyzing] = useState(false);
  const [analyzed, setAnalyzed] = useState(true);
  const [recording, setRecording] = useState(false);
  const t = translations[lang];
  const current = cases[selectedCase];

  const statusTone = current.quality > 80 ? "Yuqori" : current.quality > 60 ? "O‘rtacha" : "Past";
  const diagnosis = t[current.diagnosisKey];
  const murmur = t[current.murmurKey];
  const recommendation = t[current.recKey];
  const explanation = current.explain[lang];

  const runAnalysis = () => {
    setAnalyzed(false);
    setIsAnalyzing(true);
    setTimeout(() => {
      setIsAnalyzing(false);
      setAnalyzed(true);
    }, 1800);
  };

  const bgColor = current.color === "emerald" ? "from-emerald-500 to-teal-500" : current.color === "slate" ? "from-slate-500 to-slate-700" : current.color === "rose" ? "from-rose-500 to-pink-600" : "from-amber-500 to-orange-500";

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-50 via-white to-cyan-50 p-3 text-slate-900 md:p-8">
      <div className="mx-auto max-w-7xl">
        <header className="mb-5 overflow-hidden rounded-[2rem] border border-cyan-100 bg-white/90 p-5 shadow-xl shadow-cyan-900/5 backdrop-blur">
          <div className="flex flex-col gap-5 md:flex-row md:items-center md:justify-between">
            <div className="flex items-center gap-4">
              <div className="flex h-16 w-16 items-center justify-center rounded-3xl bg-gradient-to-br from-cyan-500 to-teal-500 text-white shadow-lg shadow-cyan-500/25">
                <HeartPulse className="h-9 w-9" />
              </div>
              <div>
                <div className="flex items-center gap-2">
                  <h1 className="text-3xl font-black tracking-tight text-slate-950 md:text-4xl">CardioSound <span className="text-teal-600">AI</span></h1>
                  <span className="rounded-full bg-teal-50 px-3 py-1 text-xs font-bold text-teal-700">DEMO</span>
                </div>
                <p className="mt-1 text-sm font-medium text-slate-500 md:text-base">{t.appSubtitle}</p>
              </div>
            </div>
            <div className="flex flex-wrap gap-2">
              <div className="flex items-center gap-2 rounded-2xl border border-slate-200 bg-slate-50 px-3 py-2">
                <Languages className="h-4 w-4 text-cyan-600" />
                <span className="text-xs font-bold text-slate-500">{t.language}</span>
                {[
                  ["uz", "O‘zbek"],
                  ["ru", "Рус"],
                  ["en", "Eng"],
                ].map(([key, label]) => (
                  <button key={key} onClick={() => setLang(key)} className={`rounded-xl px-3 py-1 text-sm font-bold transition ${lang === key ? "bg-cyan-600 text-white shadow" : "bg-white text-slate-600 hover:bg-cyan-50"}`}>{label}</button>
                ))}
              </div>
            </div>
          </div>
        </header>

        <main className="grid gap-5 lg:grid-cols-[1.1fr_.9fr]">
          <section className="space-y-5">
            <div className="rounded-[2rem] border border-slate-200 bg-white p-5 shadow-xl shadow-cyan-900/5">
              <div className="mb-4 flex flex-col gap-3 md:flex-row md:items-center md:justify-between">
                <div>
                  <h2 className="flex items-center gap-2 text-2xl font-black text-slate-950"><Stethoscope className="h-6 w-6 text-cyan-600" /> {t.phonocardiogram}</h2>
                  <p className="text-sm text-slate-500">{mode === "student" ? t.studentHint : t.doctorHint}</p>
                </div>
                <div className="flex gap-2 rounded-2xl bg-slate-100 p-1">
                  <button onClick={() => setMode("student")} className={`flex items-center gap-2 rounded-xl px-3 py-2 text-sm font-bold transition ${mode === "student" ? "bg-white text-cyan-700 shadow" : "text-slate-500 hover:text-slate-800"}`}><GraduationCap className="h-4 w-4" /> {t.student}</button>
                  <button onClick={() => setMode("doctor")} className={`flex items-center gap-2 rounded-xl px-3 py-2 text-sm font-bold transition ${mode === "doctor" ? "bg-white text-cyan-700 shadow" : "text-slate-500 hover:text-slate-800"}`}><UserRound className="h-4 w-4" /> {t.doctor}</button>
                </div>
              </div>

              <div className="mb-4 grid gap-3 md:grid-cols-[1fr_auto_auto] md:items-end">
                <label className="block">
                  <span className="mb-2 block text-xs font-bold uppercase tracking-wide text-slate-500">{t.chooseCase}</span>
                  <select value={selectedCase} onChange={(e) => { setSelectedCase(e.target.value); setAnalyzed(true); }} className="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 font-bold text-slate-800 outline-none ring-cyan-500/30 focus:ring-4">
                    <option value="normal">{t.normal}</option>
                    <option value="mitral">{t.mitral}</option>
                    <option value="aortic">{t.aortic}</option>
                    <option value="pda">{t.pda}</option>
                    <option value="noise">{t.noise}</option>
                  </select>
                </label>
                <button onClick={() => setRecording((v) => !v)} className={`flex items-center justify-center gap-2 rounded-2xl px-4 py-3 font-bold text-white shadow-lg transition ${recording ? "bg-rose-600 shadow-rose-500/20" : "bg-cyan-600 shadow-cyan-500/20 hover:bg-cyan-700"}`}>
                  {recording ? <PauseCircle className="h-5 w-5" /> : <Mic className="h-5 w-5" />} {recording ? "Recording..." : t.record}
                </button>
                <button className="flex items-center justify-center gap-2 rounded-2xl border border-slate-200 bg-white px-4 py-3 font-bold text-slate-700 shadow-sm transition hover:bg-slate-50">
                  <Upload className="h-5 w-5 text-cyan-600" /> {t.upload}
                </button>
              </div>

              <Waveform selectedCase={selectedCase} isAnalyzing={isAnalyzing || recording} />

              <div className="mt-5 flex flex-wrap gap-3">
                <button onClick={runAnalysis} className="flex items-center gap-2 rounded-2xl bg-gradient-to-r from-cyan-600 to-teal-600 px-5 py-3 font-black text-white shadow-lg shadow-cyan-500/20 transition hover:scale-[1.01]">
                  <Brain className="h-5 w-5" /> {t.start}
                </button>
                <button onClick={() => { setSelectedCase("normal"); setAnalyzed(true); setRecording(false); }} className="flex items-center gap-2 rounded-2xl border border-slate-200 bg-white px-5 py-3 font-bold text-slate-700 transition hover:bg-slate-50">
                  <RefreshCw className="h-5 w-5" /> {t.reset}
                </button>
              </div>
            </div>

            <div className="rounded-[2rem] border border-slate-200 bg-white p-5 shadow-xl shadow-cyan-900/5">
              <h3 className="mb-4 text-xl font-black text-slate-950">AI pipeline</h3>
              <Pipeline t={t} active={isAnalyzing} />
            </div>
          </section>

          <aside className="space-y-5">
            <motion.div
              key={`${selectedCase}-${analyzed}-${lang}`}
              initial={{ opacity: 0, y: 12 }}
              animate={{ opacity: 1, y: 0 }}
              className="overflow-hidden rounded-[2rem] border border-slate-200 bg-white shadow-xl shadow-cyan-900/5"
            >
              <div className={`bg-gradient-to-r ${bgColor} p-5 text-white`}>
                <div className="mb-3 flex items-center justify-between">
                  <div className="flex items-center gap-2 text-sm font-bold opacity-95"><ClipboardCheck className="h-5 w-5" /> {t.analysis}</div>
                  <span className="rounded-full bg-white/20 px-3 py-1 text-xs font-bold">{t.patient}: CS-0007</span>
                </div>
                <h2 className="text-2xl font-black">{analyzed ? diagnosis : "Analyzing..."}</h2>
                <p className="mt-1 text-sm opacity-90">{mode === "student" ? t.learning : t.clinical}</p>
              </div>
              <div className="space-y-4 p-5">
                <div className="grid grid-cols-3 gap-3">
                  <MetricCard icon={ShieldCheck} label={t.signal} value={`${current.quality}%`} tone="teal" />
                  <MetricCard icon={Activity} label={t.murmur} value={murmur} tone="cyan" />
                  <MetricCard icon={CheckCircle2} label={t.confidence} value={`${current.confidence}%`} tone="amber" />
                </div>

                <div className="rounded-2xl border border-slate-200 bg-slate-50 p-4">
                  <div className="mb-2 flex items-center gap-2 font-black text-slate-900"><Brain className="h-5 w-5 text-cyan-600" /> {t.explain}</div>
                  <p className="text-sm leading-relaxed text-slate-600">{explanation}</p>
                </div>

                <div className="rounded-2xl border border-teal-200 bg-teal-50 p-4">
                  <div className="mb-2 flex items-center gap-2 font-black text-teal-900"><FileText className="h-5 w-5" /> {t.recommendation}</div>
                  <p className="text-sm leading-relaxed text-teal-800">{recommendation}</p>
                </div>

                <button className="flex w-full items-center justify-center gap-2 rounded-2xl bg-slate-950 px-5 py-3 font-black text-white shadow-lg transition hover:bg-slate-800">
                  <Download className="h-5 w-5" /> {t.export}
                </button>
              </div>
            </motion.div>

            <div className="rounded-[2rem] border border-cyan-100 bg-gradient-to-br from-cyan-50 to-white p-5 shadow-xl shadow-cyan-900/5">
              <h3 className="mb-4 flex items-center gap-2 text-xl font-black text-slate-950"><Globe2 className="h-6 w-6 text-cyan-600" /> 3 tilli natija</h3>
              <div className="grid gap-3">
                {[
                  ["O‘zbek", translations.uz[current.diagnosisKey], translations.uz[current.recKey]],
                  ["Русский", translations.ru[current.diagnosisKey], translations.ru[current.recKey]],
                  ["English", translations.en[current.diagnosisKey], translations.en[current.recKey]],
                ].map(([language, diag, rec]) => (
                  <div key={language} className="rounded-2xl border border-white bg-white/80 p-4 shadow-sm">
                    <div className="mb-1 text-sm font-black text-cyan-700">{language}</div>
                    <div className="font-bold text-slate-900">{diag}</div>
                    <div className="mt-1 line-clamp-2 text-xs text-slate-500">{rec}</div>
                  </div>
                ))}
              </div>
            </div>

            <div className="rounded-[2rem] border border-amber-200 bg-amber-50 p-4 text-sm leading-relaxed text-amber-900">
              <b>Safety note:</b> {t.disclaimer}
            </div>
          </aside>
        </main>
      </div>
    </div>
  );
}
