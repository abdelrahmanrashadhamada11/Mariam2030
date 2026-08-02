
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover" />
<title>عالم مريم</title>
<meta name="description" content="نظام حياة يومي متكامل لمريم: مهام، عمل، تربية، تعلّم، عبادات، قراءة، صحة، ترفيه، ومال — في مكان واحد." />
<meta name="theme-color" content="#170F1C" />
<meta name="mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
<meta name="apple-mobile-web-app-title" content="عالم مريم" />
<link rel="manifest" href="manifest.json" />
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0' stop-color='%23E5688F'/%3E%3Cstop offset='1' stop-color='%239C7EDB'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='100' height='100' rx='26' fill='url(%23g)'/%3E%3Ctext x='50' y='71' font-family='Georgia,serif' font-size='58' font-weight='700' fill='white' text-anchor='middle'%3EM%3C/text%3E%3C/svg%3E" />
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Cdefs%3E%3ClinearGradient id='g' x1='0' y1='0' x2='1' y2='1'%3E%3Cstop offset='0' stop-color='%23E5688F'/%3E%3Cstop offset='1' stop-color='%239C7EDB'/%3E%3C/linearGradient%3E%3C/defs%3E%3Crect width='100' height='100' rx='26' fill='url(%23g)'/%3E%3Ctext x='50' y='71' font-family='Georgia,serif' font-size='58' font-weight='700' fill='white' text-anchor='middle'%3EM%3C/text%3E%3C/svg%3E" />

<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="importmap">
{
  "imports": {
    "react": "https://esm.sh/react@18",
    "react-dom/client": "https://esm.sh/react-dom@18/client",
    "lucide-react": "https://esm.sh/lucide-react@0.383.0?external=react"
  }
}
</script>

<style>
  html, body { height: 100%; }
  body { margin: 0; overscroll-behavior-y: none; }
  #root { min-height: 100vh; }
  @supports (padding: max(0px)) {
    body { padding-top: env(safe-area-inset-top); padding-bottom: env(safe-area-inset-bottom); }
  }
</style>
</head>
<body>
<div id="root">
  <div style="min-height:100vh;display:flex;align-items:center;justify-content:center;background:#170F1C;font-family:sans-serif;color:#B79FC4;">
    جارِ تحميل عالم مريم…
  </div>
</div>

<script>
  /* ============================================================
     طبقة تخزين محلية دائمة على الجهاز (تعمل بلا إنترنت بالكامل)
     ============================================================ */
  (function () {
    const NS = "mariam_life_os_v2__";
    function hasLocalStorage() {
      try {
        const k = "__t__" + NS;
        localStorage.setItem(k, "1");
        localStorage.removeItem(k);
        return true;
      } catch (e) {
        return false;
      }
    }
    const memoryFallback = {};
    const canUseLS = hasLocalStorage();

    window.storage = {
      async get(key /*, shared */) {
        if (canUseLS) {
          const raw = localStorage.getItem(NS + key);
          if (raw === null) throw new Error("key not found");
          return { key, value: raw, shared: false };
        }
        if (!(key in memoryFallback)) throw new Error("key not found");
        return { key, value: memoryFallback[key], shared: false };
      },
      async set(key, value /*, shared */) {
        if (canUseLS) {
          localStorage.setItem(NS + key, value);
        } else {
          memoryFallback[key] = value;
        }
        return { key, value, shared: false };
      },
      async delete(key /*, shared */) {
        if (canUseLS) {
          const existed = localStorage.getItem(NS + key) !== null;
          localStorage.removeItem(NS + key);
          return { key, deleted: existed, shared: false };
        }
        const existed = key in memoryFallback;
        delete memoryFallback[key];
        return { key, deleted: existed, shared: false };
      },
      async list(prefix /*, shared */) {
        const keys = [];
        if (canUseLS) {
          for (let i = 0; i < localStorage.length; i++) {
            const k = localStorage.key(i);
            if (k && k.startsWith(NS)) {
              const clean = k.slice(NS.length);
              if (!prefix || clean.startsWith(prefix)) keys.push(clean);
            }
          }
        } else {
          Object.keys(memoryFallback).forEach((k) => {
            if (!prefix || k.startsWith(prefix)) keys.push(k);
          });
        }
        return { keys, prefix, shared: false };
      },
    };
  })();

  if ("serviceWorker" in navigator) {
    window.addEventListener("load", () => {
      navigator.serviceWorker.register("sw.js").catch(() => {});
    });
  }
</script>

<script type="text/babel" data-presets="react" data-type="module">
import React, { useState, useEffect, useMemo, useRef, useCallback } from "react";
import ReactDOM from "react-dom/client";
import {
  LayoutDashboard, CheckSquare, Sparkles, Video, BookOpen, HeartPulse,
  GraduationCap, Wallet, ClipboardList, Plus, Trash2, X, Check, ChevronLeft,
  Clock, TrendingUp, Menu, Circle, CheckCircle2, AlertTriangle, Star,
  Droplet, Moon as MoonIcon, Dumbbell, Scale, Briefcase, Home as HomeIcon,
  Search, Download, DownloadCloud, UploadCloud, Baby, Library, Mic,
  Feather, Heart, Clapperboard, Target, FolderKanban, Users, Palette,
  Film, Smile, Trophy, Flame, Repeat, Wifi, WifiOff, CloudUpload,
  BookHeart, Sun, Coffee, Gamepad2, Music, Sunrise, Gift, PenLine,
  ListChecks, Calendar, ChevronDown, Rows3, PartyPopper, Compass
} from "lucide-react";

/* ============================================================
   عالم مريم — نظام حياة يومي متكامل
   يشمل: المهام، العمل والإبداع، التعلّم والقراءة، الإيمان،
   الصحة، الأسرة والتربية، الترفيه ووقت الفراغ، المنزل والمال، والتخطيط.
   هوية بصرية: داكنة نسائية دافئة — وردي + بنفسجي + نحاسي ذهبي
   خطوط: Cairo (عناوين عصرية جريئة) + Almarai (نصوص مريحة القراءة)
   العنصر المميز: "دائرة التوازن" — رسم شعاعي يلخّص جوانب الحياة كلها
   تخزين: محلي بالكامل على الجهاز (يعمل أوفلاين) + نسخ احتياطية JSON
   يمكن رفعها لأي مساحة سحابية (آيكلاود/جوجل درايف) للمزامنة اليدوية.
   ============================================================ */

const FONT_LINK_ID = "mariam-fonts";
function useFonts() {
  useEffect(() => {
    if (document.getElementById(FONT_LINK_ID)) return;
    const link = document.createElement("link");
    link.id = FONT_LINK_ID;
    link.rel = "stylesheet";
    link.href =
      "https://fonts.googleapis.com/css2?family=Cairo:wght@600;700;800;900&family=Almarai:wght@400;700;800&display=swap";
    document.head.appendChild(link);
  }, []);
}

/* ---------------- الألوان ---------------- */
const PALETTE = {
  bg: "#170F1C",
  surface: "#221726",
  surfaceAlt: "#2B1C30",
  elevated: "#34233B",
  border: "#3D2B44",
  ink: "#F6EEF6",
  inkSoft: "#B79FC4",
  inkFaint: "#8A7391",
  accent: "#E5688F",
  accentSoft: "#3D2432",
  night: "#9C7EDB",
  nightSoft: "#2B2338",
  gold: "#E7B36B",
  goldSoft: "#3B2E20",
  mint: "#6FBFA0",
  mintSoft: "#1F332C",
  sky: "#7FA6E0",
  skySoft: "#20293C",
  amber: "#F0A65C",
  amberSoft: "#3A2A1C",
  danger: "#E5677E",
  dangerSoft: "#3A2028",
};

const uid = () => Math.random().toString(36).slice(2, 10) + Date.now().toString(36).slice(-4);
const todayISO = () => new Date().toISOString().slice(0, 10);
const isoDaysAgo = (n) => {
  const d = new Date();
  d.setDate(d.getDate() - n);
  return d.toISOString().slice(0, 10);
};
const fmtDate = (iso) => {
  if (!iso) return "—";
  try {
    return new Date(iso + "T00:00:00").toLocaleDateString("ar-EG", { day: "numeric", month: "long" });
  } catch {
    return iso;
  }
};
const fmtDateShort = (iso) => {
  if (!iso) return "—";
  try {
    return new Date(iso + "T00:00:00").toLocaleDateString("ar-EG", { day: "numeric", month: "short" });
  } catch {
    return iso;
  }
};
const fmtMoney = (n) => {
  const v = Number(n) || 0;
  return v.toLocaleString("ar-EG") + " ج.م";
};
const startOfWeek = (d) => {
  const date = new Date(d);
  const day = date.getDay();
  date.setDate(date.getDate() - day);
  date.setHours(0, 0, 0, 0);
  return date;
};
const endOfWeek = (d) => {
  const s = startOfWeek(d);
  const e = new Date(s);
  e.setDate(e.getDate() + 6);
  e.setHours(23, 59, 59, 999);
  return e;
};
const clamp = (n, a, b) => Math.max(a, Math.min(b, n));

/* ---------------- تخزين دائم ---------------- */
const STORAGE_KEY = "mariam-life-os-db-v2";

function emptyDB() {
  return {
    dailyTasks: [],
    workTasks: [],
    ideas: [],
    contentPlan: [],
    brand: { videos: 0, reels: 0, posts: 0, stories: 0, collabs: 0, targets: [] },
    books: [],
    projects: [],
    clients: [],
    learningCategories: [
      { id: uid(), name: "مهارة جديدة", hours: 0 },
      { id: uid(), name: "لغة أجنبية", hours: 0 },
      { id: uid(), name: "تطوير العمل", hours: 0 },
    ],
    learningLog: [],
    deen: {
      prayers: {},
      wird: {},
      azkar: {},
      fasting: {},
      sadaqah: [],
      hifz: { surah: "", ayah: "", percent: 0 },
      hifzLog: [],
      monthlyNotes: "",
    },
    health: {
      sleep: {},
      water: {},
      exercise: {},
      mood: {},
      weightLog: [],
    },
    rashad: {
      needs: [],
      parentingGoals: [],
      dailyLessons: [],
      milestones: [],
      notes: "",
    },
    leisure: {
      hobbies: [
        { id: uid(), name: "رسم / حرف يدوية", weeklyGoal: 1 },
        { id: uid(), name: "مشاهدة مسلسل / فيلم", weeklyGoal: 2 },
      ],
      activityLog: [],
      watchlist: [],
    },
    journal: { entries: [] },
    home: { expenses: [], income: [] },
    plans: { daily: [], weekly: [], monthly: [], yearly: [] },
    habits: [
      { id: uid(), name: "قراءة", icon: "book", done: {} },
      { id: uid(), name: "شرب الماء الكافي", icon: "drop", done: {} },
      { id: uid(), name: "وقت مع رشاد", icon: "baby", done: {} },
      { id: uid(), name: "وِرد قرآني", icon: "quran", done: {} },
      { id: uid(), name: "راحة / وقت لنفسي", icon: "heart", done: {} },
    ],
  };
}

function deepMerge(base, extra) {
  const out = { ...base };
  Object.keys(extra || {}).forEach((k) => {
    if (
      extra[k] && typeof extra[k] === "object" && !Array.isArray(extra[k]) &&
      base[k] && typeof base[k] === "object" && !Array.isArray(base[k])
    ) {
      out[k] = deepMerge(base[k], extra[k]);
    } else if (extra[k] !== undefined) {
      out[k] = extra[k];
    }
  });
  return out;
}

function useDB() {
  const [db, setDB] = useState(null);
  const [status, setStatus] = useState("loading");
  const [lastSaved, setLastSaved] = useState(null);
  const [saving, setSaving] = useState(false);
  const [online, setOnline] = useState(typeof navigator !== "undefined" ? navigator.onLine : true);
  const saveTimer = useRef(null);

  useEffect(() => {
    const on = () => setOnline(true);
    const off = () => setOnline(false);
    window.addEventListener("online", on);
    window.addEventListener("offline", off);
    return () => {
      window.removeEventListener("online", on);
      window.removeEventListener("offline", off);
    };
  }, []);

  useEffect(() => {
    (async () => {
      try {
        const res = await window.storage.get(STORAGE_KEY, false);
        if (res && res.value) {
          const parsed = JSON.parse(res.value);
          setDB(deepMerge(emptyDB(), parsed));
        } else {
          setDB(emptyDB());
        }
        setStatus("ready");
      } catch {
        setDB(emptyDB());
        setStatus("ready");
      }
    })();
  }, []);

  const update = useCallback((updater) => {
    setDB((prev) => {
      const next = typeof updater === "function" ? updater(prev) : updater;
      if (saveTimer.current) clearTimeout(saveTimer.current);
      setSaving(true);
      saveTimer.current = setTimeout(async () => {
        try {
          await window.storage.set(STORAGE_KEY, JSON.stringify(next), false);
          setLastSaved(new Date());
        } catch {
          /* تجاهل فشل الحفظ */
        } finally {
          setSaving(false);
        }
      }, 300);
      return next;
    });
  }, []);

  const exportJSON = useCallback(() => {
    if (!db) return;
    const blob = new Blob([JSON.stringify(db, null, 2)], { type: "application/json" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `mariam-backup-${todayISO()}.json`;
    document.body.appendChild(a);
    a.click();
    a.remove();
    URL.revokeObjectURL(url);
  }, [db]);

  const importJSON = useCallback(
    (file) => {
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          update(() => deepMerge(emptyDB(), parsed));
        } catch {
          alert("تعذّرت قراءة الملف — تأكدي أنه نسخة احتياطية صحيحة من التطبيق.");
        }
      };
      reader.readAsText(file);
    },
    [update]
  );

  return { db, update, status, lastSaved, saving, online, exportJSON, importJSON };
}

/* ---------------- أقسام التطبيق ---------------- */
const SECTIONS = [
  { group: "الرئيسية", items: [{ id: "dashboard", label: "لوحة القيادة", icon: LayoutDashboard }] },
  {
    group: "يوميّاتي",
    items: [
      { id: "dailytasks", label: "المهام اليومية", icon: CheckSquare },
      { id: "habits", label: "العادات", icon: Repeat },
      { id: "journal", label: "يوميات وتأملات", icon: PenLine },
    ],
  },
  {
    group: "العمل والإبداع",
    items: [
      { id: "worktasks", label: "مهام الشغل", icon: Briefcase },
      { id: "projects", label: "المشاريع والتعاونات", icon: FolderKanban },
      { id: "clients", label: "الرعاة والعملاء", icon: Users },
      { id: "ideas", label: "الأفكار", icon: Sparkles },
      { id: "contentplan", label: "خطة المحتوى", icon: Video },
      { id: "brand", label: "البراند الشخصي", icon: Star },
    ],
  },
  {
    group: "التعلّم والقراءة",
    items: [
      { id: "learning", label: "التعلّم والمهارات", icon: GraduationCap },
      { id: "books", label: "القراءة", icon: Library },
    ],
  },
  { group: "الإيمان والعبادة", items: [{ id: "deen", label: "القرآن والعبادات", icon: BookOpen }] },
  { group: "الصحة والجسد", items: [{ id: "health", label: "الصحة", icon: HeartPulse }] },
  { group: "الأسرة والتربية", items: [{ id: "rashad", label: "رشاد والتربية", icon: Baby }] },
  { group: "الترفيه ووقت الفراغ", items: [{ id: "leisure", label: "هوايات وترفيه", icon: Gamepad2 }] },
  { group: "المنزل والمال", items: [{ id: "home", label: "مصاريف ودخل البيت", icon: Wallet }] },
  { group: "التخطيط", items: [{ id: "plans", label: "الخطط والأهداف", icon: ClipboardList }] },
  { group: "النظام", items: [{ id: "settings", label: "النسخ الاحتياطي", icon: DownloadCloud }] },
];

/* ---------------- عناصر واجهة عامة ---------------- */
function Card({ t, children, className = "", style = {}, animated = true }) {
  return (
    <div
      className={`rounded-2xl border ${animated ? "fade-up" : ""} ${className}`}
      style={{ background: t.surface, borderColor: t.border, ...style }}
    >
      {children}
    </div>
  );
}

function SectionTitle({ t, title, subtitle, icon: Icon, right }) {
  return (
    <div className="flex items-center justify-between gap-3 mb-6 flex-wrap fade-up">
      <div className="flex items-center gap-3">
        {Icon && (
          <div
            className="w-11 h-11 rounded-2xl flex items-center justify-center shrink-0 icon-pop"
            style={{ background: `linear-gradient(135deg, ${t.accentSoft}, ${t.nightSoft})`, color: t.accent }}
          >
            <Icon size={22} />
          </div>
        )}
        <div>
          <h1 className="text-2xl font-extrabold" style={{ color: t.ink, fontFamily: "Cairo" }}>{title}</h1>
          {subtitle && <p className="text-sm mt-0.5" style={{ color: t.inkSoft }}>{subtitle}</p>}
        </div>
      </div>
      {right}
    </div>
  );
}

function ProgressBar({ t, percent, color, height = 8 }) {
  const p = clamp(percent || 0, 0, 100);
  return (
    <div className="w-full rounded-full overflow-hidden" style={{ background: t.surfaceAlt, height }}>
      <div className="h-full rounded-full bar-grow" style={{ "--w": `${p}%`, background: color || t.accent }} />
    </div>
  );
}

function IconBtn({ t, onClick, children, title, danger, active }) {
  return (
    <button
      onClick={onClick}
      title={title}
      className="w-8 h-8 rounded-lg flex items-center justify-center transition-all shrink-0 active:scale-90"
      style={{
        color: danger ? t.danger : active ? t.accent : t.inkSoft,
        background: active ? t.accentSoft : "transparent",
      }}
      onMouseEnter={(e) => { if (!active) e.currentTarget.style.background = danger ? t.dangerSoft : t.surfaceAlt; }}
      onMouseLeave={(e) => { if (!active) e.currentTarget.style.background = "transparent"; }}
    >
      {children}
    </button>
  );
}

function TextInput({ t, ...props }) {
  return (
    <input
      {...props}
      className="w-full px-3 py-2 rounded-lg text-sm outline-none border transition-colors focus-glow"
      style={{ background: t.bg, borderColor: t.border, color: t.ink }}
    />
  );
}
function TextArea({ t, ...props }) {
  return (
    <textarea
      {...props}
      className="w-full px-3 py-2 rounded-lg text-sm outline-none border transition-colors resize-none focus-glow"
      style={{ background: t.bg, borderColor: t.border, color: t.ink }}
    />
  );
}
function Select({ t, children, ...props }) {
  return (
    <select {...props} className="w-full px-3 py-2 rounded-lg text-sm outline-none border focus-glow" style={{ background: t.bg, borderColor: t.border, color: t.ink }}>
      {children}
    </select>
  );
}

function PrimaryBtn({ t, onClick, children, icon: Icon }) {
  return (
    <button
      onClick={onClick}
      className="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-bold transition-transform active:scale-95 shadow-btn"
      style={{ background: `linear-gradient(135deg, ${t.accent}, ${t.night})`, color: "#fff", fontFamily: "Cairo" }}
    >
      {Icon && <Icon size={16} />}
      {children}
    </button>
  );
}

function GhostBtn({ t, onClick, children, icon: Icon }) {
  return (
    <button
      onClick={onClick}
      className="flex items-center gap-2 px-4 py-2 rounded-lg text-sm font-bold border transition-colors active:scale-95"
      style={{ borderColor: t.border, color: t.ink, fontFamily: "Cairo" }}
    >
      {Icon && <Icon size={16} />}
      {children}
    </button>
  );
}

/* ---------------- دائرة التوازن (العنصر المميز) ---------------- */
function LifeWheel({ t, domains }) {
  const n = domains.length;
  const size = 260;
  const cx = size / 2;
  const cy = size / 2;
  const rMax = 96;
  const angle = (i) => (Math.PI * 2 * i) / n - Math.PI / 2;

  const points = domains.map((d, i) => {
    const r = (clamp(d.percent, 0, 100) / 100) * rMax;
    const a = angle(i);
    return [cx + r * Math.cos(a), cy + r * Math.sin(a)];
  });
  const outline = domains.map((d, i) => {
    const a = angle(i);
    return [cx + rMax * Math.cos(a), cy + rMax * Math.sin(a)];
  });

  const poly = (pts) => pts.map((p) => p.join(",")).join(" ");
  const avg = Math.round(domains.reduce((s, d) => s + clamp(d.percent, 0, 100), 0) / n);

  return (
    <svg width={size} height={size} viewBox={`0 0 ${size} ${size}`} className="wheel-in">
      {[0.33, 0.66, 1].map((f, idx) => (
        <polygon key={idx} points={poly(outline.map(([x, y]) => [cx + (x - cx) * f, cy + (y - cy) * f]))} fill="none" stroke={t.border} strokeWidth="1" />
      ))}
      {outline.map(([x, y], i) => (
        <line key={i} x1={cx} y1={cy} x2={x} y2={y} stroke={t.border} strokeWidth="1" />
      ))}
      <polygon points={poly(points)} fill={t.accent} fillOpacity="0.25" stroke={t.accent} strokeWidth="2" />
      {points.map(([x, y], i) => (
        <circle key={i} cx={x} cy={y} r="4" fill={domains[i].color || t.accent} />
      ))}
      <circle cx={cx} cy={cy} r="30" fill={t.surface} stroke={t.border} />
      <text x={cx} y={cy - 2} fill={t.ink} fontSize="18" fontWeight="800" fontFamily="Cairo" textAnchor="middle">{avg}%</text>
      <text x={cx} y={cy + 14} fill={t.inkSoft} fontSize="8" fontFamily="Almarai" textAnchor="middle">توازن</text>
      {outline.map(([x, y], i) => {
        const a = angle(i);
        const lx = cx + (rMax + 28) * Math.cos(a);
        const ly = cy + (rMax + 28) * Math.sin(a);
        return (
          <text key={i} x={lx} y={ly} fill={t.inkSoft} fontSize="11" fontFamily="Almarai" fontWeight="700" textAnchor="middle" dominantBaseline="middle">
            {domains[i].label}
          </text>
        );
      })}
    </svg>
  );
}

/* ---------------- قائمة سجلات عامة (CRUD مبسط + بحث) ---------------- */
function RecordList({ t, title, icon: Icon, fields, items, onAdd, onDelete, renderExtra, emptyHint, searchable = true }) {
  const [open, setOpen] = useState(false);
  const [draft, setDraft] = useState({});
  const [query, setQuery] = useState("");

  const submit = () => {
    const hasAny = fields.some((f) => (draft[f.key] || "").toString().trim());
    if (!hasAny) return;
    onAdd({ id: uid(), ...draft });
    setDraft({});
    setOpen(false);
  };

  const filtered = useMemo(() => {
    if (!query.trim()) return items;
    const q = query.trim().toLowerCase();
    return items.filter((it) => fields.some((f) => (it[f.key] || "").toString().toLowerCase().includes(q)));
  }, [items, query, fields]);

  return (
    <Card t={t} className="p-5">
      <div className="flex items-center justify-between mb-4 gap-2 flex-wrap">
        <div className="flex items-center gap-2">
          {Icon && <Icon size={18} style={{ color: t.accent }} />}
          {title && <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>{title}</h3>}
          <span className="text-xs px-2 py-0.5 rounded-full" style={{ background: t.surfaceAlt, color: t.inkSoft }}>{items.length}</span>
        </div>
        <div className="flex items-center gap-2">
          {searchable && items.length > 3 && (
            <div className="relative">
              <Search size={13} style={{ position: "absolute", right: 8, top: 9, color: t.inkSoft }} />
              <input
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                placeholder="بحث..."
                className="text-xs pr-6 pl-2 py-1.5 rounded-lg border outline-none"
                style={{ background: t.bg, borderColor: t.border, color: t.ink, width: 110 }}
              />
            </div>
          )}
          <IconBtn t={t} onClick={() => setOpen((v) => !v)} title="إضافة" active={open}>
            {open ? <X size={16} /> : <Plus size={16} />}
          </IconBtn>
        </div>
      </div>

      {open && (
        <div className="mb-4 p-3 rounded-xl grid gap-2 slide-open" style={{ background: t.surfaceAlt }}>
          <div className="grid gap-2" style={{ gridTemplateColumns: `repeat(${Math.min(2, fields.length)}, 1fr)` }}>
            {fields.map((f) => (
              <div key={f.key}>
                <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>{f.label}</label>
                {f.type === "select" ? (
                  <Select t={t} value={draft[f.key] || ""} onChange={(e) => setDraft({ ...draft, [f.key]: e.target.value })}>
                    <option value="">—</option>
                    {f.options.map((o) => (<option key={o} value={o}>{o}</option>))}
                  </Select>
                ) : f.type === "textarea" ? (
                  <TextArea t={t} rows={2} value={draft[f.key] || ""} onChange={(e) => setDraft({ ...draft, [f.key]: e.target.value })} placeholder={f.placeholder || ""} />
                ) : (
                  <TextInput
                    t={t}
                    type={f.type || "text"}
                    value={draft[f.key] || ""}
                    onChange={(e) => setDraft({ ...draft, [f.key]: e.target.value })}
                    placeholder={f.placeholder || ""}
                  />
                )}
              </div>
            ))}
          </div>
          <div className="flex justify-end">
            <PrimaryBtn t={t} onClick={submit} icon={Check}>حفظ</PrimaryBtn>
          </div>
        </div>
      )}

      {items.length === 0 ? (
        <p className="text-sm py-4 text-center" style={{ color: t.inkSoft }}>{emptyHint || "لا توجد عناصر بعد"}</p>
      ) : filtered.length === 0 ? (
        <p className="text-sm py-4 text-center" style={{ color: t.inkSoft }}>لا نتائج مطابقة لبحثك.</p>
      ) : (
        <div className="space-y-2">
          {filtered.map((it, idx) => (
            <div key={it.id} className="flex items-center justify-between gap-3 p-3 rounded-xl border list-item-in" style={{ borderColor: t.border, animationDelay: `${Math.min(idx, 8) * 40}ms` }}>
              <div className="min-w-0 flex-1">
                <p className="font-bold text-sm truncate" style={{ color: t.ink, fontFamily: "Cairo" }}>{it[fields[0].key] || "—"}</p>
                <div className="flex flex-wrap gap-x-3 gap-y-0.5 mt-1">
                  {fields.slice(1).map((f) => it[f.key] && (
                    <span key={f.key} className="text-xs" style={{ color: t.inkSoft }}>{f.label}: {it[f.key]}</span>
                  ))}
                </div>
                {renderExtra && renderExtra(it)}
              </div>
              <IconBtn t={t} danger onClick={() => onDelete(it.id)} title="حذف">
                <Trash2 size={15} />
              </IconBtn>
            </div>
          ))}
        </div>
      )}
    </Card>
  );
}

function AddInline({ t, onAdd, placeholder }) {
  const [v, setV] = useState("");
  return (
    <div className="flex items-center gap-1">
      <TextInput
        t={t}
        value={v}
        onChange={(e) => setV(e.target.value)}
        placeholder={placeholder}
        style={{ width: 150 }}
        onKeyDown={(e) => {
          if (e.key === "Enter" && v.trim()) { onAdd(v.trim()); setV(""); }
        }}
      />
      <IconBtn t={t} onClick={() => { if (v.trim()) { onAdd(v.trim()); setV(""); } }}>
        <Plus size={15} />
      </IconBtn>
    </div>
  );
}

function EmptyState({ t, icon: Icon, text }) {
  return (
    <div className="flex flex-col items-center justify-center py-8 gap-2 text-center">
      <Icon size={26} style={{ color: t.inkFaint }} />
      <p className="text-sm" style={{ color: t.inkSoft }}>{text}</p>
    </div>
  );
}

/* ============================================================
   لوحة القيادة
   ============================================================ */
function Dashboard({ t, db, update, setActiveSection }) {
  const today = todayISO();
  const dailyToday = db.dailyTasks.filter((x) => x.date === today);
  const dailyDoneToday = dailyToday.filter((x) => x.status === "مكتملة");
  const workToday = db.workTasks.filter((x) => x.date === today);
  const workDoneToday = workToday.filter((x) => x.status === "مكتملة");

  const weekS = startOfWeek(new Date());
  const weekE = endOfWeek(new Date());
  const allTasks = [...db.dailyTasks, ...db.workTasks];
  const tasksWeek = allTasks.filter((x) => x.date && new Date(x.date) >= weekS && new Date(x.date) <= weekE);
  const doneWeek = tasksWeek.filter((x) => x.status === "مكتملة");

  const pct = (a, b) => (b === 0 ? 0 : Math.round((a / b) * 100));

  const priorities = allTasks.filter((x) => x.status !== "مكتملة" && x.priority === "عالية").slice(0, 3);

  const monthStr = today.slice(0, 7);
  const homeExpMonth = db.home.expenses.filter((e) => e.date && e.date.startsWith(monthStr)).reduce((s, e) => s + (Number(e.amount) || 0), 0);

  const learningHours = db.learningLog.reduce((s, l) => s + (Number(l.hours) || 0), 0);
  const readingNow = db.books.filter((b) => b.status === "جارية القراءة").length;

  const contentWeek = db.contentPlan.filter((c) => c.date && new Date(c.date) >= weekS && new Date(c.date) <= weekE);
  const publishedWeek = contentWeek.filter((c) => c.status === "تم النشر").length;
  const lessonsWeek = db.rashad.dailyLessons.filter((l) => l.date && new Date(l.date) >= weekS && new Date(l.date) <= weekE).length;

  const hifzPct = Number(db.deen.hifz.percent) || 0;
  const prayerDaysWeek = Object.keys(db.deen.prayers).filter((d) => new Date(d) >= weekS && new Date(d) <= weekE);
  const prayerPctWeek = prayerDaysWeek.length
    ? Math.round(prayerDaysWeek.reduce((s, d) => {
        const rec = db.deen.prayers[d] || {};
        const doneCount = Object.values(rec).filter(Boolean).length;
        return s + (doneCount / 5) * 100;
      }, 0) / prayerDaysWeek.length)
    : 0;

  const water = Number(db.health.water[today]) || 0;
  const activityWeek = db.leisure.activityLog.filter((a) => a.date && new Date(a.date) >= weekS && new Date(a.date) <= weekE);

  const domains = [
    { label: "المهام", percent: pct(doneWeek.length, tasksWeek.length || 1), color: t.accent },
    { label: "العمل", percent: Math.min(100, publishedWeek * 20), color: t.amber },
    { label: "التعلّم", percent: Math.min(100, readingNow * 20 + learningHours * 4), color: t.sky },
    { label: "الإيمان", percent: Math.max(hifzPct, prayerPctWeek), color: t.gold },
    { label: "الصحة", percent: Math.min(100, water * 12.5), color: t.mint },
    { label: "التربية", percent: Math.min(100, lessonsWeek * 20), color: "#C1667E" },
    { label: "الترفيه", percent: Math.min(100, activityWeek.length * 25), color: t.night },
  ];

  const StatTile = ({ label, value, icon: Icon, color, onClick }) => (
    <Card t={t} className="p-4 cursor-pointer hover-lift">
      <div onClick={onClick} className="flex items-center justify-between">
        <div>
          <p className="text-xs mb-1" style={{ color: t.inkSoft }}>{label}</p>
          <p className="text-xl font-extrabold" style={{ color: t.ink, fontFamily: "Cairo" }}>{value}</p>
        </div>
        <div className="w-9 h-9 rounded-lg flex items-center justify-center" style={{ background: (color || t.accent) + "22", color: color || t.accent }}>
          <Icon size={18} />
        </div>
      </div>
    </Card>
  );

  const hour = new Date().getHours();
  const greeting = hour < 5 ? "سهرة هادئة" : hour < 12 ? "صباح الخير" : hour < 17 ? "نهارك سعيد" : hour < 21 ? "مساء الخير" : "مساء هادئ";

  return (
    <div>
      <SectionTitle
        t={t}
        title="لوحة القيادة"
        subtitle={`${greeting} يا مريم — ${new Date().toLocaleDateString("ar-EG", { weekday: "long", day: "numeric", month: "long" })}`}
        icon={Compass}
      />

      <div className="grid grid-cols-2 md:grid-cols-4 gap-3 mb-4">
        <StatTile label="مهام اليوم" value={`${dailyDoneToday.length}/${dailyToday.length}`} icon={CheckSquare} onClick={() => setActiveSection("dailytasks")} />
        <StatTile label="مهام الشغل اليوم" value={`${workDoneToday.length}/${workToday.length}`} icon={Briefcase} color={t.night} onClick={() => setActiveSection("worktasks")} />
        <StatTile label="إنجاز الأسبوع" value={`${pct(doneWeek.length, tasksWeek.length)}%`} icon={TrendingUp} color={t.gold} />
        <StatTile label="محتوى منشور هذا الأسبوع" value={publishedWeek} icon={Video} color={t.amber} onClick={() => setActiveSection("contentplan")} />
      </div>

      <div className="grid grid-cols-1 lg:grid-cols-3 gap-4">
        <Card t={t} className="p-5 lg:col-span-2">
          <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>أهم 3 أولويات</h3>
          {priorities.length === 0 ? (
            <p className="text-sm" style={{ color: t.inkSoft }}>لا توجد أولويات عالية غير منجزة — أضيفي مهامًا من "المهام اليومية" أو "مهام الشغل".</p>
          ) : (
            <div className="space-y-2">
              {priorities.map((p) => (
                <div key={p.id} className="flex items-center gap-3 p-3 rounded-xl border" style={{ borderColor: t.border }}>
                  <div className="w-2 h-2 rounded-full pulse-dot" style={{ background: t.danger }} />
                  <div className="flex-1">
                    <p className="text-sm font-bold" style={{ color: t.ink }}>{p.title}</p>
                    <p className="text-xs" style={{ color: t.inkSoft }}>{fmtDate(p.date)}</p>
                  </div>
                </div>
              ))}
            </div>
          )}

          <div className="grid grid-cols-2 md:grid-cols-3 gap-3 mt-5">
            <div>
              <p className="text-xs mb-1" style={{ color: t.inkSoft }}>مصاريف البيت هذا الشهر</p>
              <p className="font-extrabold" style={{ color: t.ink, fontFamily: "Cairo" }}>{fmtMoney(homeExpMonth)}</p>
            </div>
            <div>
              <p className="text-xs mb-1" style={{ color: t.inkSoft }}>كتب جارية القراءة</p>
              <p className="font-extrabold" style={{ color: t.ink, fontFamily: "Cairo" }}>{readingNow}</p>
            </div>
            <div>
              <p className="text-xs mb-1" style={{ color: t.inkSoft }}>ساعات التعلّم</p>
              <p className="font-extrabold" style={{ color: t.ink, fontFamily: "Cairo" }}>{learningHours}</p>
            </div>
          </div>

          <div className="mt-5">
            <div className="flex justify-between mb-1">
              <span className="text-xs font-bold" style={{ color: t.ink }}>ماء اليوم</span>
              <span className="text-xs" style={{ color: t.inkSoft }}>{water}/8 أكواب</span>
            </div>
            <ProgressBar t={t} percent={water * 12.5} color={t.mint} />
          </div>
        </Card>

        <Card t={t} className="p-5 flex flex-col items-center justify-center">
          <h3 className="font-bold mb-2 self-start" style={{ color: t.ink, fontFamily: "Cairo" }}>دائرة التوازن</h3>
          <LifeWheel t={t} domains={domains} />
        </Card>
      </div>
    </div>
  );
}

/* ============================================================
   قوائم المهام (يومية / شغل)
   ============================================================ */
function TaskListView({ t, db, update, dbKey, title, subtitle, icon, domainLabel, domainPlaceholder, projectLabel }) {
  const [open, setOpen] = useState(false);
  const [draft, setDraft] = useState({ date: todayISO(), priority: "متوسطة" });
  const [filter, setFilter] = useState("الكل");
  const items = db[dbKey];

  const addItem = () => {
    if (!draft.title || !draft.title.trim()) return;
    update((prev) => ({
      ...prev,
      [dbKey]: [{ id: uid(), status: "قيد الانتظار", ...draft }, ...prev[dbKey]],
    }));
    setDraft({ date: todayISO(), priority: "متوسطة" });
    setOpen(false);
  };

  const toggleStatus = (id) => {
    update((prev) => ({
      ...prev,
      [dbKey]: prev[dbKey].map((it) =>
        it.id === id
          ? { ...it, status: it.status === "مكتملة" ? "قيد الانتظار" : it.status === "قيد الانتظار" ? "جارية" : "مكتملة" }
          : it
      ),
    }));
  };

  const removeItem = (id) => {
    update((prev) => ({ ...prev, [dbKey]: prev[dbKey].filter((it) => it.id !== id) }));
  };

  const filtered = useMemo(() => {
    let list = [...items].sort((a, b) => (a.date || "").localeCompare(b.date || ""));
    if (filter === "اليوم") list = list.filter((x) => x.date === todayISO());
    else if (filter === "غير منجزة") list = list.filter((x) => x.status !== "مكتملة");
    else if (filter === "مكتملة") list = list.filter((x) => x.status === "مكتملة");
    return list;
  }, [items, filter]);

  const statusStyle = (s) =>
    s === "مكتملة" ? { bg: t.mintSoft, color: t.mint, Icon: CheckCircle2 }
    : s === "جارية" ? { bg: t.skySoft, color: t.sky, Icon: Clock }
    : { bg: t.surfaceAlt, color: t.inkSoft, Icon: Circle };

  const priorityColor = (p) => (p === "عالية" ? t.danger : p === "متوسطة" ? t.amber : t.inkFaint);

  return (
    <div>
      <SectionTitle
        t={t}
        title={title}
        subtitle={subtitle}
        icon={icon}
        right={<PrimaryBtn t={t} onClick={() => setOpen((v) => !v)} icon={open ? X : Plus}>{open ? "إغلاق" : "مهمة جديدة"}</PrimaryBtn>}
      />

      {open && (
        <Card t={t} className="p-4 mb-4 slide-open">
          <div className="grid gap-3 md:grid-cols-2">
            <div className="md:col-span-2">
              <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>عنوان المهمة</label>
              <TextInput t={t} value={draft.title || ""} onChange={(e) => setDraft({ ...draft, title: e.target.value })} placeholder="اكتبي المهمة هنا..." />
            </div>
            <div>
              <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>{domainLabel}</label>
              <TextInput t={t} value={draft.domain || ""} onChange={(e) => setDraft({ ...draft, domain: e.target.value })} placeholder={domainPlaceholder} />
            </div>
            <div>
              <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>{projectLabel}</label>
              <TextInput t={t} value={draft.project || ""} onChange={(e) => setDraft({ ...draft, project: e.target.value })} />
            </div>
            <div>
              <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>التاريخ</label>
              <TextInput t={t} type="date" value={draft.date || ""} onChange={(e) => setDraft({ ...draft, date: e.target.value })} />
            </div>
            <div>
              <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>الأولوية</label>
              <Select t={t} value={draft.priority || "متوسطة"} onChange={(e) => setDraft({ ...draft, priority: e.target.value })}>
                <option value="عالية">عالية</option>
                <option value="متوسطة">متوسطة</option>
                <option value="منخفضة">منخفضة</option>
              </Select>
            </div>
          </div>
          <div className="flex justify-end mt-3">
            <PrimaryBtn t={t} onClick={addItem} icon={Check}>حفظ المهمة</PrimaryBtn>
          </div>
        </Card>
      )}

      <div className="flex gap-2 mb-4 overflow-x-auto pb-1">
        {["الكل", "اليوم", "غير منجزة", "مكتملة"].map((f) => (
          <button
            key={f}
            onClick={() => setFilter(f)}
            className="px-3 py-1.5 rounded-full text-xs font-bold whitespace-nowrap transition-colors"
            style={{ background: filter === f ? t.accent : t.surfaceAlt, color: filter === f ? "#fff" : t.inkSoft, fontFamily: "Cairo" }}
          >
            {f}
          </button>
        ))}
      </div>

      {filtered.length === 0 ? (
        <Card t={t} className="p-6"><EmptyState t={t} icon={ClipboardList} text="لا توجد مهام مطابقة — أضيفي مهمة جديدة لتبدأ يومك." /></Card>
      ) : (
        <div className="space-y-2">
          {filtered.map((it, idx) => {
            const st = statusStyle(it.status);
            return (
              <Card key={it.id} t={t} className="p-3 list-item-in" style={{ animationDelay: `${Math.min(idx, 10) * 35}ms` }}>
                <div className="flex items-center gap-3">
                  <button onClick={() => toggleStatus(it.id)} className="w-8 h-8 rounded-lg flex items-center justify-center shrink-0 transition-transform active:scale-90" style={{ background: st.bg, color: st.color }}>
                    <st.Icon size={17} />
                  </button>
                  <div className="min-w-0 flex-1">
                    <p className="font-bold text-sm truncate" style={{ color: it.status === "مكتملة" ? t.inkFaint : t.ink, textDecoration: it.status === "مكتملة" ? "line-through" : "none", fontFamily: "Cairo" }}>
                      {it.title}
                    </p>
                    <div className="flex flex-wrap gap-x-3 gap-y-0.5 mt-1">
                      {it.domain && <span className="text-xs" style={{ color: t.inkSoft }}>{domainLabel}: {it.domain}</span>}
                      {it.project && <span className="text-xs" style={{ color: t.inkSoft }}>{projectLabel}: {it.project}</span>}
                      {it.date && <span className="text-xs" style={{ color: t.inkSoft }}>{fmtDate(it.date)}</span>}
                    </div>
                  </div>
                  <span className="text-xs px-2 py-1 rounded-full shrink-0" style={{ background: priorityColor(it.priority) + "22", color: priorityColor(it.priority) }}>{it.priority}</span>
                  <IconBtn t={t} danger onClick={() => removeItem(it.id)} title="حذف"><Trash2 size={15} /></IconBtn>
                </div>
              </Card>
            );
          })}
        </div>
      )}
    </div>
  );
}

/* ============================================================
   الأفكار
   ============================================================ */
function IdeasView({ t, db, update }) {
  const addIdea = (item) => update((p) => ({ ...p, ideas: [item, ...p.ideas] }));
  const delIdea = (id) => update((p) => ({ ...p, ideas: p.ideas.filter((x) => x.id !== id) }));
  return (
    <div>
      <SectionTitle t={t} title="الأفكار" subtitle="كل فكرة تخطر ببالك — سجّليها قبل ما تفلت" icon={Sparkles} />
      <RecordList
        t={t}
        items={db.ideas}
        onAdd={addIdea}
        onDelete={delIdea}
        emptyHint="لا توجد أفكار مسجّلة بعد — أضيفي أول فكرة."
        fields={[
          { key: "text", label: "الفكرة", placeholder: "اكتبي الفكرة هنا..." },
          { key: "category", label: "التصنيف", placeholder: "مثال: محتوى، عمل، منزل، شخصي" },
        ]}
      />
    </div>
  );
}

/* ============================================================
   خطة المحتوى
   ============================================================ */
function ContentPlanView({ t, db, update }) {
  const addItem = (item) => update((p) => ({ ...p, contentPlan: [item, ...p.contentPlan] }));
  const delItem = (id) => update((p) => ({ ...p, contentPlan: p.contentPlan.filter((x) => x.id !== id) }));
  const cycleStatus = (id) => {
    const order = ["فكرة", "قيد التصوير", "قيد المونتاج", "تم النشر"];
    update((p) => ({
      ...p,
      contentPlan: p.contentPlan.map((x) => {
        if (x.id !== id) return x;
        const i = order.indexOf(x.status);
        return { ...x, status: order[(i + 1) % order.length] };
      }),
    }));
  };
  const statusColor = (s) => (s === "تم النشر" ? t.mint : s === "قيد المونتاج" ? t.sky : s === "قيد التصوير" ? t.amber : t.inkSoft);

  return (
    <div>
      <SectionTitle t={t} title="خطة المحتوى" subtitle="اضغطي على الحالة لتحديثها تلقائيًا عبر مراحل الإنتاج" icon={Video} />
      <RecordList
        t={t}
        items={db.contentPlan}
        onAdd={(item) => addItem({ ...item, status: "فكرة" })}
        onDelete={delItem}
        emptyHint="لا يوجد محتوى مخطط له بعد."
        fields={[
          { key: "title", label: "عنوان المحتوى" },
          { key: "platform", label: "المنصة", placeholder: "مثال: تيك توك، انستجرام، يوتيوب" },
          { key: "date", label: "تاريخ النشر", type: "date" },
        ]}
        renderExtra={(it) => (
          <button
            onClick={() => cycleStatus(it.id)}
            className="text-xs mt-2 px-2 py-1 rounded-full font-bold inline-block transition-colors"
            style={{ background: statusColor(it.status) + "22", color: statusColor(it.status), fontFamily: "Cairo" }}
          >
            {it.status}
          </button>
        )}
      />
    </div>
  );
}

/* ============================================================
   البراند الشخصي
   ============================================================ */
function BrandView({ t, db, update }) {
  const b = db.brand;
  const setField = (k, v) => update((p) => ({ ...p, brand: { ...p.brand, [k]: v } }));
  const addTarget = (text) => update((p) => ({ ...p, brand: { ...p.brand, targets: [{ id: uid(), text, done: false }, ...p.brand.targets] } }));
  const toggleTarget = (id) => update((p) => ({ ...p, brand: { ...p.brand, targets: p.brand.targets.map((x) => x.id === id ? { ...x, done: !x.done } : x) } }));
  const delTarget = (id) => update((p) => ({ ...p, brand: { ...p.brand, targets: p.brand.targets.filter((x) => x.id !== id) } }));

  const stats = [
    { key: "videos", label: "فيديوهات", icon: Clapperboard, color: t.accent },
    { key: "reels", label: "ريلز", icon: Sparkles, color: t.night },
    { key: "posts", label: "منشورات", icon: Star, color: t.gold },
    { key: "stories", label: "ستوريز", icon: Circle, color: t.sky },
    { key: "collabs", label: "تعاونات", icon: Users, color: t.mint },
  ];

  return (
    <div>
      <SectionTitle t={t} title="البراند الشخصي" subtitle="تتبّع إنتاجك ونموّك كصانعة محتوى" icon={Star} />
      <div className="grid grid-cols-2 md:grid-cols-5 gap-3 mb-4">
        {stats.map((s) => (
          <Card t={t} key={s.key} className="p-4 text-center hover-lift">
            <div className="w-9 h-9 rounded-lg flex items-center justify-center mx-auto mb-2" style={{ background: s.color + "22", color: s.color }}>
              <s.icon size={17} />
            </div>
            <input
              type="number"
              value={b[s.key]}
              onChange={(e) => setField(s.key, Number(e.target.value) || 0)}
              className="w-full text-center text-lg font-extrabold outline-none bg-transparent"
              style={{ color: t.ink, fontFamily: "Cairo" }}
            />
            <p className="text-xs mt-1" style={{ color: t.inkSoft }}>{s.label}</p>
          </Card>
        ))}
      </div>
      <Card t={t} className="p-5">
        <div className="flex items-center justify-between mb-3">
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>أهداف البراند</h3>
          <AddInline t={t} onAdd={addTarget} placeholder="هدف جديد..." />
        </div>
        {b.targets.length === 0 ? (
          <EmptyState t={t} icon={Target} text="أضيفي أهدافًا لبراندك الشخصي لمتابعتها هنا." />
        ) : (
          <div className="space-y-2">
            {b.targets.map((tg) => (
              <div key={tg.id} className="flex items-center gap-3 p-2.5 rounded-xl border list-item-in" style={{ borderColor: t.border }}>
                <button onClick={() => toggleTarget(tg.id)} className="w-6 h-6 rounded-md flex items-center justify-center shrink-0" style={{ background: tg.done ? t.mintSoft : t.surfaceAlt, color: tg.done ? t.mint : t.inkFaint }}>
                  {tg.done && <Check size={14} />}
                </button>
                <span className="flex-1 text-sm" style={{ color: tg.done ? t.inkFaint : t.ink, textDecoration: tg.done ? "line-through" : "none" }}>{tg.text}</span>
                <IconBtn t={t} danger onClick={() => delTarget(tg.id)}><Trash2 size={14} /></IconBtn>
              </div>
            ))}
          </div>
        )}
      </Card>
    </div>
  );
}

/* ============================================================
   المشاريع والعملاء
   ============================================================ */
function ProjectsView({ t, db, update }) {
  const addItem = (item) => update((p) => ({ ...p, projects: [item, ...p.projects] }));
  const delItem = (id) => update((p) => ({ ...p, projects: p.projects.filter((x) => x.id !== id) }));
  return (
    <div>
      <SectionTitle t={t} title="المشاريع والتعاونات" subtitle="تابعي مشاريعك مع العملاء والجهات المتعاونة" icon={FolderKanban} />
      <RecordList
        t={t}
        items={db.projects}
        onAdd={addItem}
        onDelete={delItem}
        emptyHint="لا توجد مشاريع مسجّلة بعد."
        fields={[
          { key: "name", label: "اسم المشروع" },
          { key: "client", label: "الجهة" },
          { key: "status", label: "الحالة", type: "select", options: ["مقترح", "جارٍ", "منتهٍ", "متوقف"] },
          { key: "deadline", label: "الموعد النهائي", type: "date" },
        ]}
      />
    </div>
  );
}

function ClientsView({ t, db, update }) {
  const addItem = (item) => update((p) => ({ ...p, clients: [item, ...p.clients] }));
  const delItem = (id) => update((p) => ({ ...p, clients: p.clients.filter((x) => x.id !== id) }));
  return (
    <div>
      <SectionTitle t={t} title="الرعاة والعملاء" subtitle="بيانات التواصل ومتابعة الاتفاقيات" icon={Users} />
      <RecordList
        t={t}
        items={db.clients}
        onAdd={addItem}
        onDelete={delItem}
        emptyHint="لا يوجد عملاء مسجّلون بعد."
        fields={[
          { key: "name", label: "الاسم" },
          { key: "contact", label: "وسيلة التواصل" },
          { key: "notes", label: "ملاحظات", type: "textarea" },
        ]}
      />
    </div>
  );
}

/* ============================================================
   القراءة
   ============================================================ */
function BooksView({ t, db, update }) {
  const addItem = (item) => update((p) => ({ ...p, books: [{ ...item, status: item.status || "على القائمة" }, ...p.books] }));
  const delItem = (id) => update((p) => ({ ...p, books: p.books.filter((x) => x.id !== id) }));
  const cycleStatus = (id) => {
    const order = ["على القائمة", "جارية القراءة", "تم الانتهاء"];
    update((p) => ({
      ...p,
      books: p.books.map((x) => {
        if (x.id !== id) return x;
        const i = order.indexOf(x.status);
        return { ...x, status: order[(i + 1) % order.length] };
      }),
    }));
  };
  const statusColor = (s) => (s === "تم الانتهاء" ? t.mint : s === "جارية القراءة" ? t.sky : t.inkSoft);
  const finished = db.books.filter((b) => b.status === "تم الانتهاء").length;

  return (
    <div>
      <SectionTitle t={t} title="القراءة" subtitle={`أنهيتِ ${finished} كتاب حتى الآن — استمري 📚`} icon={Library} />
      <RecordList
        t={t}
        items={db.books}
        onAdd={addItem}
        onDelete={delItem}
        emptyHint="أضيفي أول كتاب لقائمتك."
        fields={[
          { key: "title", label: "العنوان" },
          { key: "author", label: "الكاتب" },
        ]}
        renderExtra={(it) => (
          <button onClick={() => cycleStatus(it.id)} className="text-xs mt-2 px-2 py-1 rounded-full font-bold inline-block" style={{ background: statusColor(it.status) + "22", color: statusColor(it.status), fontFamily: "Cairo" }}>
            {it.status}
          </button>
        )}
      />
    </div>
  );
}

/* ============================================================
   التعلّم والمهارات
   ============================================================ */
function LearningView({ t, db, update }) {
  const addCategory = (name) => update((p) => ({ ...p, learningCategories: [...p.learningCategories, { id: uid(), name, hours: 0 }] }));
  const delCategory = (id) => update((p) => ({ ...p, learningCategories: p.learningCategories.filter((c) => c.id !== id) }));
  const [logDraft, setLogDraft] = useState({ date: todayISO(), hours: "" });

  const addLog = () => {
    if (!logDraft.category || !logDraft.hours) return;
    update((p) => ({
      ...p,
      learningLog: [{ id: uid(), ...logDraft, hours: Number(logDraft.hours) }, ...p.learningLog],
      learningCategories: p.learningCategories.map((c) => c.name === logDraft.category ? { ...c, hours: c.hours + Number(logDraft.hours) } : c),
    }));
    setLogDraft({ date: todayISO(), hours: "" });
  };

  const totalHours = db.learningCategories.reduce((s, c) => s + c.hours, 0);

  return (
    <div>
      <SectionTitle t={t} title="التعلّم والمهارات" subtitle={`إجمالي ساعات التعلّم: ${totalHours} ساعة`} icon={GraduationCap} />

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center justify-between mb-3">
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>مجالات التعلّم</h3>
          <AddInline t={t} onAdd={addCategory} placeholder="مجال جديد..." />
        </div>
        <div className="space-y-3">
          {db.learningCategories.map((c) => (
            <div key={c.id}>
              <div className="flex justify-between mb-1">
                <span className="text-sm font-bold" style={{ color: t.ink }}>{c.name}</span>
                <div className="flex items-center gap-2">
                  <span className="text-xs" style={{ color: t.inkSoft }}>{c.hours} ساعة</span>
                  <IconBtn t={t} danger onClick={() => delCategory(c.id)}><Trash2 size={13} /></IconBtn>
                </div>
              </div>
              <ProgressBar t={t} percent={Math.min(100, c.hours * 4)} color={t.sky} />
            </div>
          ))}
        </div>
      </Card>

      <Card t={t} className="p-5">
        <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>تسجيل جلسة تعلّم</h3>
        <div className="grid gap-2 md:grid-cols-3">
          <Select t={t} value={logDraft.category || ""} onChange={(e) => setLogDraft({ ...logDraft, category: e.target.value })}>
            <option value="">اختاري المجال</option>
            {db.learningCategories.map((c) => (<option key={c.id} value={c.name}>{c.name}</option>))}
          </Select>
          <TextInput t={t} type="number" min="0" step="0.5" value={logDraft.hours} onChange={(e) => setLogDraft({ ...logDraft, hours: e.target.value })} placeholder="عدد الساعات" />
          <TextInput t={t} type="date" value={logDraft.date} onChange={(e) => setLogDraft({ ...logDraft, date: e.target.value })} />
        </div>
        <div className="flex justify-end mt-3">
          <PrimaryBtn t={t} onClick={addLog} icon={Check}>حفظ الجلسة</PrimaryBtn>
        </div>
        {db.learningLog.length > 0 && (
          <div className="mt-4 space-y-1.5 max-h-56 overflow-y-auto">
            {db.learningLog.slice(0, 12).map((l) => (
              <div key={l.id} className="flex justify-between text-xs p-2 rounded-lg" style={{ background: t.surfaceAlt }}>
                <span style={{ color: t.ink }}>{l.category}</span>
                <span style={{ color: t.inkSoft }}>{l.hours} ساعة — {fmtDateShort(l.date)}</span>
              </div>
            ))}
          </div>
        )}
      </Card>
    </div>
  );
}

/* ============================================================
   القرآن والعبادات
   ============================================================ */
function DeenView({ t, db, update }) {
  const today = todayISO();
  const deen = db.deen;
  const prayers = ["الفجر", "الظهر", "العصر", "المغرب", "العشاء"];
  const todayPrayers = deen.prayers[today] || {};

  const togglePrayer = (p) => {
    update((prev) => ({
      ...prev,
      deen: { ...prev.deen, prayers: { ...prev.deen.prayers, [today]: { ...(prev.deen.prayers[today] || {}), [p]: !(prev.deen.prayers[today] || {})[p] } } },
    }));
  };

  const toggleWird = () => update((prev) => ({ ...prev, deen: { ...prev.deen, wird: { ...prev.deen.wird, [today]: !prev.deen.wird[today] } } }));
  const toggleAzkar = (kind) => update((prev) => ({ ...prev, deen: { ...prev.deen, azkar: { ...prev.deen.azkar, [today]: { ...(prev.deen.azkar[today] || {}), [kind]: !(prev.deen.azkar[today] || {})[kind] } } } }));
  const toggleFasting = () => update((prev) => ({ ...prev, deen: { ...prev.deen, fasting: { ...prev.deen.fasting, [today]: !prev.deen.fasting[today] } } }));

  const todayAzkar = deen.azkar[today] || {};

  const setHifz = (k, v) => update((prev) => ({ ...prev, deen: { ...prev.deen, hifz: { ...prev.deen.hifz, [k]: v } } }));
  const logHifz = () => {
    if (!deen.hifz.surah) return;
    update((prev) => ({
      ...prev,
      deen: { ...prev.deen, hifzLog: [{ id: uid(), date: today, surah: prev.deen.hifz.surah, ayah: prev.deen.hifz.ayah }, ...prev.deen.hifzLog] },
    }));
  };

  const addSadaqah = (text) => update((prev) => ({ ...prev, deen: { ...prev.deen, sadaqah: [{ id: uid(), date: today, text }, ...prev.deen.sadaqah] } }));
  const delSadaqah = (id) => update((prev) => ({ ...prev, deen: { ...prev.deen, sadaqah: prev.deen.sadaqah.filter((x) => x.id !== id) } }));

  const prayerCountToday = prayers.filter((p) => todayPrayers[p]).length;

  return (
    <div>
      <SectionTitle t={t} title="القرآن والعبادات" subtitle="رفقًا بنفسك — استمراريتك أهم من كمالها" icon={BookOpen} />

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center justify-between mb-3">
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>صلوات اليوم</h3>
          <span className="text-xs px-2 py-1 rounded-full" style={{ background: t.goldSoft, color: t.gold }}>{prayerCountToday}/5</span>
        </div>
        <div className="grid grid-cols-5 gap-2">
          {prayers.map((p) => (
            <button
              key={p}
              onClick={() => togglePrayer(p)}
              className="flex flex-col items-center gap-1.5 py-3 rounded-xl border transition-all active:scale-95"
              style={{ borderColor: todayPrayers[p] ? t.gold : t.border, background: todayPrayers[p] ? t.goldSoft : "transparent" }}
            >
              <Sunrise size={16} color={todayPrayers[p] ? t.gold : t.inkFaint} />
              <span className="text-xs font-bold" style={{ color: todayPrayers[p] ? t.gold : t.inkSoft }}>{p}</span>
            </button>
          ))}
        </div>
      </Card>

      <div className="grid md:grid-cols-2 gap-4 mb-4">
        <Card t={t} className="p-5">
          <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>الورد والأذكار والصيام</h3>
          <div className="space-y-2">
            <button onClick={toggleWird} className="w-full flex items-center justify-between p-3 rounded-xl border" style={{ borderColor: deen.wird[today] ? t.mint : t.border, background: deen.wird[today] ? t.mintSoft : "transparent" }}>
              <span className="text-sm font-bold" style={{ color: deen.wird[today] ? t.mint : t.ink }}>الورد القرآني اليومي</span>
              {deen.wird[today] ? <CheckCircle2 size={18} color={t.mint} /> : <Circle size={18} color={t.inkFaint} />}
            </button>
            <button onClick={() => toggleAzkar("morning")} className="w-full flex items-center justify-between p-3 rounded-xl border" style={{ borderColor: todayAzkar.morning ? t.sky : t.border, background: todayAzkar.morning ? t.skySoft : "transparent" }}>
              <span className="text-sm font-bold" style={{ color: todayAzkar.morning ? t.sky : t.ink }}>أذكار الصباح</span>
              {todayAzkar.morning ? <CheckCircle2 size={18} color={t.sky} /> : <Circle size={18} color={t.inkFaint} />}
            </button>
            <button onClick={() => toggleAzkar("evening")} className="w-full flex items-center justify-between p-3 rounded-xl border" style={{ borderColor: todayAzkar.evening ? t.night : t.border, background: todayAzkar.evening ? t.nightSoft : "transparent" }}>
              <span className="text-sm font-bold" style={{ color: todayAzkar.evening ? t.night : t.ink }}>أذكار المساء</span>
              {todayAzkar.evening ? <CheckCircle2 size={18} color={t.night} /> : <Circle size={18} color={t.inkFaint} />}
            </button>
            <button onClick={toggleFasting} className="w-full flex items-center justify-between p-3 rounded-xl border" style={{ borderColor: deen.fasting[today] ? t.amber : t.border, background: deen.fasting[today] ? t.amberSoft : "transparent" }}>
              <span className="text-sm font-bold" style={{ color: deen.fasting[today] ? t.amber : t.ink }}>صيام اليوم</span>
              {deen.fasting[today] ? <CheckCircle2 size={18} color={t.amber} /> : <Circle size={18} color={t.inkFaint} />}
            </button>
          </div>
        </Card>

        <Card t={t} className="p-5">
          <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>الحفظ</h3>
          <div className="grid grid-cols-2 gap-2 mb-2">
            <TextInput t={t} value={deen.hifz.surah} onChange={(e) => setHifz("surah", e.target.value)} placeholder="السورة الحالية" />
            <TextInput t={t} value={deen.hifz.ayah} onChange={(e) => setHifz("ayah", e.target.value)} placeholder="رقم الآية" />
          </div>
          <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>نسبة الحفظ الكلية: {deen.hifz.percent}%</label>
          <input type="range" min="0" max="100" value={deen.hifz.percent} onChange={(e) => setHifz("percent", Number(e.target.value))} className="w-full mb-2" />
          <PrimaryBtn t={t} onClick={logHifz} icon={Check}>تسجيل جلسة حفظ اليوم</PrimaryBtn>
          {deen.hifzLog.length > 0 && (
            <div className="mt-3 space-y-1 max-h-28 overflow-y-auto">
              {deen.hifzLog.slice(0, 6).map((h) => (
                <div key={h.id} className="text-xs flex justify-between p-1.5 rounded-lg" style={{ background: t.surfaceAlt, color: t.inkSoft }}>
                  <span>{h.surah} {h.ayah && `— آية ${h.ayah}`}</span>
                  <span>{fmtDateShort(h.date)}</span>
                </div>
              ))}
            </div>
          )}
        </Card>
      </div>

      <Card t={t} className="p-5">
        <div className="flex items-center justify-between mb-3">
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>الصدقة والأعمال الصالحة</h3>
          <AddInline t={t} onAdd={addSadaqah} placeholder="عمل خير جديد..." />
        </div>
        {deen.sadaqah.length === 0 ? (
          <EmptyState t={t} icon={Gift} text="سجّلي كل عمل خير — قليله كثير." />
        ) : (
          <div className="space-y-1.5 max-h-40 overflow-y-auto">
            {deen.sadaqah.map((s) => (
              <div key={s.id} className="flex items-center justify-between text-xs p-2 rounded-lg" style={{ background: t.surfaceAlt }}>
                <span style={{ color: t.ink }}>{s.text}</span>
                <div className="flex items-center gap-2">
                  <span style={{ color: t.inkSoft }}>{fmtDateShort(s.date)}</span>
                  <IconBtn t={t} danger onClick={() => delSadaqah(s.id)}><Trash2 size={12} /></IconBtn>
                </div>
              </div>
            ))}
          </div>
        )}
        <TextArea t={t} rows={2} value={deen.monthlyNotes} onChange={(e) => update((prev) => ({ ...prev, deen: { ...prev.deen, monthlyNotes: e.target.value } }))} placeholder="ملاحظات إيمانية للشهر..." className="mt-3" />
      </Card>
    </div>
  );
}

/* ============================================================
   الصحة
   ============================================================ */
function HealthView({ t, db, update }) {
  const today = todayISO();
  const health = db.health;
  const water = Number(health.water[today]) || 0;
  const sleep = health.sleep[today] || "";
  const exercised = !!health.exercise[today];
  const mood = health.mood[today] || "";

  const setWater = (v) => update((prev) => ({ ...prev, health: { ...prev.health, water: { ...prev.health.water, [today]: clamp(v, 0, 16) } } }));
  const setSleep = (v) => update((prev) => ({ ...prev, health: { ...prev.health, sleep: { ...prev.health.sleep, [today]: v } } }));
  const toggleExercise = () => update((prev) => ({ ...prev, health: { ...prev.health, exercise: { ...prev.health.exercise, [today]: !prev.health.exercise[today] } } }));
  const setMood = (m) => update((prev) => ({ ...prev, health: { ...prev.health, mood: { ...prev.health.mood, [today]: m } } }));

  const addWeight = (weightStr) => {
    const w = Number(weightStr);
    if (!w) return;
    update((prev) => ({ ...prev, health: { ...prev.health, weightLog: [{ id: uid(), date: today, weight: w }, ...prev.health.weightLog] } }));
  };
  const delWeight = (id) => update((prev) => ({ ...prev, health: { ...prev.health, weightLog: prev.health.weightLog.filter((x) => x.id !== id) } }));

  const moods = [
    { key: "رائعة", icon: "😄" },
    { key: "بخير", icon: "🙂" },
    { key: "متعبة", icon: "😔" },
    { key: "متوترة", icon: "😣" },
  ];

  return (
    <div>
      <SectionTitle t={t} title="الصحة" subtitle="جسدك أمانة — اهتمي به كل يوم بخطوة بسيطة" icon={HeartPulse} />

      <div className="grid md:grid-cols-3 gap-4 mb-4">
        <Card t={t} className="p-5">
          <div className="flex items-center gap-2 mb-3">
            <Droplet size={18} color={t.sky} />
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>الماء</h3>
          </div>
          <p className="text-2xl font-extrabold mb-2" style={{ color: t.ink, fontFamily: "Cairo" }}>{water} <span className="text-sm" style={{ color: t.inkSoft }}>/ 8 أكواب</span></p>
          <ProgressBar t={t} percent={water * 12.5} color={t.sky} />
          <div className="flex gap-2 mt-3">
            <GhostBtn t={t} onClick={() => setWater(water - 1)}>-</GhostBtn>
            <GhostBtn t={t} onClick={() => setWater(water + 1)}>+ كوب</GhostBtn>
          </div>
        </Card>

        <Card t={t} className="p-5">
          <div className="flex items-center gap-2 mb-3">
            <MoonIcon size={18} color={t.night} />
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>النوم</h3>
          </div>
          <TextInput t={t} type="number" step="0.5" min="0" max="14" value={sleep} onChange={(e) => setSleep(e.target.value)} placeholder="عدد ساعات النوم" />
          <p className="text-xs mt-2" style={{ color: t.inkSoft }}>هدفك: 7 إلى 8 ساعات يوميًا</p>
        </Card>

        <Card t={t} className="p-5">
          <div className="flex items-center gap-2 mb-3">
            <Dumbbell size={18} color={t.amber} />
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>الحركة</h3>
          </div>
          <button onClick={toggleExercise} className="w-full flex items-center justify-between p-3 rounded-xl border" style={{ borderColor: exercised ? t.amber : t.border, background: exercised ? t.amberSoft : "transparent" }}>
            <span className="text-sm font-bold" style={{ color: exercised ? t.amber : t.ink }}>تمرّنتُ اليوم</span>
            {exercised ? <CheckCircle2 size={18} color={t.amber} /> : <Circle size={18} color={t.inkFaint} />}
          </button>
        </Card>
      </div>

      <Card t={t} className="p-5 mb-4">
        <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>مزاجك اليوم</h3>
        <div className="grid grid-cols-4 gap-2">
          {moods.map((m) => (
            <button
              key={m.key}
              onClick={() => setMood(m.key)}
              className="flex flex-col items-center gap-1 py-3 rounded-xl border transition-all active:scale-95"
              style={{ borderColor: mood === m.key ? t.accent : t.border, background: mood === m.key ? t.accentSoft : "transparent" }}
            >
              <span className="text-xl">{m.icon}</span>
              <span className="text-xs font-bold" style={{ color: mood === m.key ? t.accent : t.inkSoft }}>{m.key}</span>
            </button>
          ))}
        </div>
      </Card>

      <Card t={t} className="p-5">
        <div className="flex items-center justify-between mb-3">
          <div className="flex items-center gap-2">
            <Scale size={18} color={t.mint} />
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>الوزن</h3>
          </div>
          <AddInline t={t} onAdd={addWeight} placeholder="الوزن بالكيلو..." />
        </div>
        {health.weightLog.length === 0 ? (
          <EmptyState t={t} icon={Scale} text="سجّلي وزنك بانتظام لمتابعة تقدّمك." />
        ) : (
          <div className="space-y-1.5 max-h-40 overflow-y-auto">
            {health.weightLog.slice(0, 8).map((w) => (
              <div key={w.id} className="flex items-center justify-between text-xs p-2 rounded-lg" style={{ background: t.surfaceAlt }}>
                <span style={{ color: t.ink }} className="font-bold">{w.weight} كجم</span>
                <div className="flex items-center gap-2">
                  <span style={{ color: t.inkSoft }}>{fmtDateShort(w.date)}</span>
                  <IconBtn t={t} danger onClick={() => delWeight(w.id)}><Trash2 size={12} /></IconBtn>
                </div>
              </div>
            ))}
          </div>
        )}
      </Card>
    </div>
  );
}

/* ============================================================
   رشاد والتربية
   ============================================================ */
function RashadView({ t, db, update }) {
  const r = db.rashad;
  const addNeed = (text) => update((p) => ({ ...p, rashad: { ...p.rashad, needs: [{ id: uid(), text, done: false }, ...p.rashad.needs] } }));
  const toggleNeed = (id) => update((p) => ({ ...p, rashad: { ...p.rashad, needs: p.rashad.needs.map((x) => x.id === id ? { ...x, done: !x.done } : x) } }));
  const delNeed = (id) => update((p) => ({ ...p, rashad: { ...p.rashad, needs: p.rashad.needs.filter((x) => x.id !== id) } }));

  const addGoal = (text) => update((p) => ({ ...p, rashad: { ...p.rashad, parentingGoals: [{ id: uid(), text }, ...p.rashad.parentingGoals] } }));
  const delGoal = (id) => update((p) => ({ ...p, rashad: { ...p.rashad, parentingGoals: p.rashad.parentingGoals.filter((x) => x.id !== id) } }));

  const addLesson = (item) => update((p) => ({ ...p, rashad: { ...p.rashad, dailyLessons: [{ id: uid(), date: todayISO(), ...item }, ...p.rashad.dailyLessons] } }));
  const delLesson = (id) => update((p) => ({ ...p, rashad: { ...p.rashad, dailyLessons: p.rashad.dailyLessons.filter((x) => x.id !== id) } }));

  const addMilestone = (item) => update((p) => ({ ...p, rashad: { ...p.rashad, milestones: [{ id: uid(), ...item }, ...p.rashad.milestones] } }));
  const delMilestone = (id) => update((p) => ({ ...p, rashad: { ...p.rashad, milestones: p.rashad.milestones.filter((x) => x.id !== id) } }));

  return (
    <div>
      <SectionTitle t={t} title="رشاد والتربية" subtitle="كل لحظة معه استثمار — وثّقيها ولا تنسي نفسك" icon={Baby} />

      <div className="grid md:grid-cols-2 gap-4 mb-4">
        <Card t={t} className="p-5">
          <div className="flex items-center justify-between mb-3">
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>احتياجات رشاد</h3>
            <AddInline t={t} onAdd={addNeed} placeholder="احتياج جديد..." />
          </div>
          {r.needs.length === 0 ? (
            <EmptyState t={t} icon={Baby} text="أضيفي احتياجات رشاد لمتابعتها." />
          ) : (
            <div className="space-y-2">
              {r.needs.map((n) => (
                <div key={n.id} className="flex items-center gap-3 p-2.5 rounded-xl border" style={{ borderColor: t.border }}>
                  <button onClick={() => toggleNeed(n.id)} className="w-6 h-6 rounded-md flex items-center justify-center shrink-0" style={{ background: n.done ? t.mintSoft : t.surfaceAlt, color: n.done ? t.mint : t.inkFaint }}>
                    {n.done && <Check size={14} />}
                  </button>
                  <span className="flex-1 text-sm" style={{ color: n.done ? t.inkFaint : t.ink, textDecoration: n.done ? "line-through" : "none" }}>{n.text}</span>
                  <IconBtn t={t} danger onClick={() => delNeed(n.id)}><Trash2 size={14} /></IconBtn>
                </div>
              ))}
            </div>
          )}
        </Card>

        <Card t={t} className="p-5">
          <div className="flex items-center justify-between mb-3">
            <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>أهداف تربوية</h3>
            <AddInline t={t} onAdd={addGoal} placeholder="هدف تربوي..." />
          </div>
          {r.parentingGoals.length === 0 ? (
            <EmptyState t={t} icon={Target} text="حدّدي أهدافك التربوية لرشاد." />
          ) : (
            <div className="space-y-1.5">
              {r.parentingGoals.map((g) => (
                <div key={g.id} className="flex items-center justify-between text-sm p-2.5 rounded-lg" style={{ background: t.surfaceAlt, color: t.ink }}>
                  <span>{g.text}</span>
                  <IconBtn t={t} danger onClick={() => delGoal(g.id)}><Trash2 size={13} /></IconBtn>
                </div>
              ))}
            </div>
          )}
        </Card>
      </div>

      <Card t={t} className="p-5 mb-4">
        <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>معالم النمو</h3>
        <RecordList
          t={t}
          items={r.milestones}
          onAdd={addMilestone}
          onDelete={delMilestone}
          searchable={false}
          emptyHint="سجّلي أول كلمة، أول خطوة، وكل معلم يفرحك."
          fields={[
            { key: "title", label: "المعلم" },
            { key: "date", label: "التاريخ", type: "date" },
            { key: "note", label: "ملاحظة", placeholder: "تفاصيل جميلة عن اللحظة..." },
          ]}
        />
      </Card>

      <Card t={t} className="p-5">
        <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>دروس ولحظات يومية</h3>
        <RecordList
          t={t}
          items={r.dailyLessons}
          onAdd={(item) => addLesson({ ...item, date: item.date || todayISO() })}
          onDelete={delLesson}
          searchable={false}
          emptyHint="وثّقي أجمل ما تعلّمه رشاد أو ما تعلّمتِه منه اليوم."
          fields={[
            { key: "title", label: "ماذا حدث؟" },
            { key: "date", label: "التاريخ", type: "date" },
          ]}
        />
        <TextArea t={t} rows={3} value={r.notes} onChange={(e) => update((p) => ({ ...p, rashad: { ...p.rashad, notes: e.target.value } }))} placeholder="ملاحظات عامة عن رشاد..." className="mt-3" />
      </Card>
    </div>
  );
}

/* ============================================================
   الترفيه ووقت الفراغ
   ============================================================ */
function LeisureView({ t, db, update }) {
  const l = db.leisure;
  const today = todayISO();
  const weekS = startOfWeek(new Date());
  const weekE = endOfWeek(new Date());

  const addHobby = (name) => update((p) => ({ ...p, leisure: { ...p.leisure, hobbies: [...p.leisure.hobbies, { id: uid(), name, weeklyGoal: 1 }] } }));
  const delHobby = (id) => update((p) => ({ ...p, leisure: { ...p.leisure, hobbies: p.leisure.hobbies.filter((x) => x.id !== id) } }));
  const setGoal = (id, v) => update((p) => ({ ...p, leisure: { ...p.leisure, hobbies: p.leisure.hobbies.map((h) => h.id === id ? { ...h, weeklyGoal: clamp(Number(v) || 0, 0, 14) } : h) } }));

  const [logDraft, setLogDraft] = useState({ hobby: "", date: today, note: "" });
  const addActivity = () => {
    if (!logDraft.hobby) return;
    update((p) => ({ ...p, leisure: { ...p.leisure, activityLog: [{ id: uid(), ...logDraft }, ...p.leisure.activityLog] } }));
    setLogDraft({ hobby: "", date: today, note: "" });
  };
  const delActivity = (id) => update((p) => ({ ...p, leisure: { ...p.leisure, activityLog: p.leisure.activityLog.filter((x) => x.id !== id) } }));

  const countThisWeek = (name) => l.activityLog.filter((a) => a.hobby === name && a.date && new Date(a.date) >= weekS && new Date(a.date) <= weekE).length;

  const addWatch = (item) => update((p) => ({ ...p, leisure: { ...p.leisure, watchlist: [{ ...item, watched: false }, ...p.leisure.watchlist] } }));
  const delWatch = (id) => update((p) => ({ ...p, leisure: { ...p.leisure, watchlist: p.leisure.watchlist.filter((x) => x.id !== id) } }));
  const toggleWatch = (id) => update((p) => ({ ...p, leisure: { ...p.leisure, watchlist: p.leisure.watchlist.map((x) => x.id === id ? { ...x, watched: !x.watched } : x) } }));

  return (
    <div>
      <SectionTitle t={t} title="هوايات وترفيه" subtitle="الراحة جزء من الإنتاجية، مش رفاهية — امنحي نفسك وقتك" icon={Gamepad2} />

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center justify-between mb-3">
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>هواياتي وأهدافها الأسبوعية</h3>
          <AddInline t={t} onAdd={addHobby} placeholder="هواية جديدة..." />
        </div>
        {l.hobbies.length === 0 ? (
          <EmptyState t={t} icon={Palette} text="أضيفي هواية تحبينها لمتابعتها هنا." />
        ) : (
          <div className="space-y-3">
            {l.hobbies.map((h) => {
              const done = countThisWeek(h.name);
              return (
                <div key={h.id}>
                  <div className="flex items-center justify-between mb-1">
                    <span className="text-sm font-bold" style={{ color: t.ink }}>{h.name}</span>
                    <div className="flex items-center gap-2">
                      <span className="text-xs" style={{ color: t.inkSoft }}>{done}/{h.weeklyGoal} أسبوعيًا</span>
                      <input type="number" min="0" max="14" value={h.weeklyGoal} onChange={(e) => setGoal(h.id, e.target.value)} className="w-12 text-xs text-center rounded-lg border outline-none py-1" style={{ background: t.bg, borderColor: t.border, color: t.ink }} />
                      <IconBtn t={t} danger onClick={() => delHobby(h.id)}><Trash2 size={13} /></IconBtn>
                    </div>
                  </div>
                  <ProgressBar t={t} percent={h.weeklyGoal ? (done / h.weeklyGoal) * 100 : 0} color={t.night} />
                </div>
              );
            })}
          </div>
        )}
      </Card>

      <Card t={t} className="p-5 mb-4">
        <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>تسجيل لحظة ترفيه</h3>
        <div className="grid gap-2 md:grid-cols-3">
          <Select t={t} value={logDraft.hobby} onChange={(e) => setLogDraft({ ...logDraft, hobby: e.target.value })}>
            <option value="">اختاري الهواية</option>
            {l.hobbies.map((h) => (<option key={h.id} value={h.name}>{h.name}</option>))}
          </Select>
          <TextInput t={t} type="date" value={logDraft.date} onChange={(e) => setLogDraft({ ...logDraft, date: e.target.value })} />
          <TextInput t={t} value={logDraft.note} onChange={(e) => setLogDraft({ ...logDraft, note: e.target.value })} placeholder="ملاحظة (اختياري)" />
        </div>
        <div className="flex justify-end mt-3">
          <PrimaryBtn t={t} onClick={addActivity} icon={Check}>تسجيل</PrimaryBtn>
        </div>
        {l.activityLog.length > 0 && (
          <div className="mt-4 space-y-1.5 max-h-44 overflow-y-auto">
            {l.activityLog.slice(0, 10).map((a) => (
              <div key={a.id} className="flex items-center justify-between text-xs p-2 rounded-lg" style={{ background: t.surfaceAlt }}>
                <span style={{ color: t.ink }}>{a.hobby}{a.note ? ` — ${a.note}` : ""}</span>
                <div className="flex items-center gap-2">
                  <span style={{ color: t.inkSoft }}>{fmtDateShort(a.date)}</span>
                  <IconBtn t={t} danger onClick={() => delActivity(a.id)}><Trash2 size={12} /></IconBtn>
                </div>
              </div>
            ))}
          </div>
        )}
      </Card>

      <Card t={t} className="p-5">
        <div className="flex items-center gap-2 mb-3">
          <Film size={18} color={t.accent} />
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>قائمة المشاهدة</h3>
        </div>
        <RecordList
          t={t}
          items={l.watchlist}
          onAdd={addWatch}
          onDelete={delWatch}
          searchable={false}
          emptyHint="أضيفي فيلمًا أو مسلسلًا تحبين مشاهدته."
          fields={[
            { key: "title", label: "العنوان" },
            { key: "type", label: "النوع", type: "select", options: ["فيلم", "مسلسل", "برنامج", "بودكاست"] },
          ]}
          renderExtra={(it) => (
            <button onClick={() => toggleWatch(it.id)} className="text-xs mt-2 px-2 py-1 rounded-full font-bold inline-flex items-center gap-1" style={{ background: it.watched ? t.mintSoft : t.surfaceAlt, color: it.watched ? t.mint : t.inkSoft, fontFamily: "Cairo" }}>
              {it.watched ? <CheckCircle2 size={12} /> : <Circle size={12} />} {it.watched ? "تمت المشاهدة" : "لم تُشاهد بعد"}
            </button>
          )}
        />
      </Card>
    </div>
  );
}

/* ============================================================
   يوميات وتأملات
   ============================================================ */
function JournalView({ t, db, update }) {
  const [draft, setDraft] = useState({ date: todayISO(), mood: "", gratitude: "", note: "" });
  const moods = ["😄", "🙂", "😐", "😔", "😣"];

  const addEntry = () => {
    if (!draft.note.trim() && !draft.gratitude.trim()) return;
    update((p) => ({ ...p, journal: { entries: [{ id: uid(), ...draft }, ...p.journal.entries] } }));
    setDraft({ date: todayISO(), mood: "", gratitude: "", note: "" });
  };
  const delEntry = (id) => update((p) => ({ ...p, journal: { entries: p.journal.entries.filter((x) => x.id !== id) } }));

  return (
    <div>
      <SectionTitle t={t} title="يوميات وتأملات" subtitle="مساحتك الخاصة — اكتبي بلا رقابة ولا حكم" icon={PenLine} />

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center gap-2 mb-3">
          {moods.map((m) => (
            <button key={m} onClick={() => setDraft({ ...draft, mood: m })} className="text-2xl w-11 h-11 rounded-xl flex items-center justify-center transition-transform active:scale-90" style={{ background: draft.mood === m ? t.accentSoft : t.surfaceAlt, outline: draft.mood === m ? `2px solid ${t.accent}` : "none" }}>
              {m}
            </button>
          ))}
        </div>
        <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>أنا ممتنة اليوم لـ...</label>
        <TextInput t={t} value={draft.gratitude} onChange={(e) => setDraft({ ...draft, gratitude: e.target.value })} placeholder="اكتبي شيئًا تشكرين عليه اليوم" className="mb-3" />
        <label className="text-xs block mb-1" style={{ color: t.inkSoft }}>خواطر اليوم</label>
        <TextArea t={t} rows={3} value={draft.note} onChange={(e) => setDraft({ ...draft, note: e.target.value })} placeholder="اكتبي ما يدور في ذهنك..." />
        <div className="flex justify-end mt-3">
          <PrimaryBtn t={t} onClick={addEntry} icon={Check}>حفظ التأمل</PrimaryBtn>
        </div>
      </Card>

      {db.journal.entries.length === 0 ? (
        <Card t={t} className="p-6"><EmptyState t={t} icon={BookHeart} text="لم تكتبي شيئًا بعد — ابدئي بسطر واحد." /></Card>
      ) : (
        <div className="space-y-2">
          {db.journal.entries.map((e, idx) => (
            <Card key={e.id} t={t} className="p-4 list-item-in" style={{ animationDelay: `${Math.min(idx, 8) * 40}ms` }}>
              <div className="flex items-start justify-between gap-3">
                <div className="flex items-start gap-3 min-w-0">
                  {e.mood && <span className="text-xl shrink-0">{e.mood}</span>}
                  <div className="min-w-0">
                    {e.gratitude && <p className="text-sm font-bold mb-1" style={{ color: t.gold }}>ممتنة لـ: {e.gratitude}</p>}
                    {e.note && <p className="text-sm leading-relaxed" style={{ color: t.ink }}>{e.note}</p>}
                    <p className="text-xs mt-1" style={{ color: t.inkSoft }}>{fmtDate(e.date)}</p>
                  </div>
                </div>
                <IconBtn t={t} danger onClick={() => delEntry(e.id)}><Trash2 size={14} /></IconBtn>
              </div>
            </Card>
          ))}
        </div>
      )}
    </div>
  );
}

/* ============================================================
   العادات
   ============================================================ */
const HABIT_ICONS = { book: BookOpen, drop: Droplet, baby: Baby, quran: Star, heart: Heart, default: Repeat };

function HabitsView({ t, db, update }) {
  const days = Array.from({ length: 7 }, (_, i) => isoDaysAgo(6 - i));
  const dayLabels = days.map((d) => new Date(d + "T00:00:00").toLocaleDateString("ar-EG", { weekday: "short" }));

  const addHabit = (name) => update((p) => ({ ...p, habits: [...p.habits, { id: uid(), name, icon: "default", done: {} }] }));
  const delHabit = (id) => update((p) => ({ ...p, habits: p.habits.filter((h) => h.id !== id) }));
  const toggleDone = (id, day) => update((p) => ({
    ...p,
    habits: p.habits.map((h) => h.id === id ? { ...h, done: { ...h.done, [day]: !h.done[day] } } : h),
  }));

  const streak = (h) => {
    let s = 0;
    for (let i = 0; i < 60; i++) {
      const d = isoDaysAgo(i);
      if (h.done[d]) s++;
      else break;
    }
    return s;
  };

  return (
    <div>
      <SectionTitle t={t} title="العادات" subtitle="التكرار الصغير اليومي هو سرّ التغيير الكبير" icon={Repeat} right={<AddInline t={t} onAdd={addHabit} placeholder="عادة جديدة..." />} />

      {db.habits.length === 0 ? (
        <Card t={t} className="p-6"><EmptyState t={t} icon={Flame} text="أضيفي أول عادة تريدين متابعتها." /></Card>
      ) : (
        <Card t={t} className="p-4 overflow-x-auto">
          <table className="w-full text-sm" style={{ minWidth: 480 }}>
            <thead>
              <tr>
                <th className="text-right py-2 px-2 font-bold" style={{ color: t.inkSoft, fontFamily: "Cairo" }}>العادة</th>
                {dayLabels.map((d, i) => (
                  <th key={i} className="text-center py-2 px-1 font-bold text-xs" style={{ color: t.inkSoft }}>{d}</th>
                ))}
                <th className="text-center py-2 px-2 font-bold text-xs" style={{ color: t.inkSoft }}>سلسلة</th>
                <th></th>
              </tr>
            </thead>
            <tbody>
              {db.habits.map((h) => {
                const Icon = HABIT_ICONS[h.icon] || HABIT_ICONS.default;
                return (
                  <tr key={h.id} className="border-t" style={{ borderColor: t.border }}>
                    <td className="py-2 px-2">
                      <div className="flex items-center gap-2">
                        <div className="w-7 h-7 rounded-lg flex items-center justify-center shrink-0" style={{ background: t.accentSoft, color: t.accent }}>
                          <Icon size={14} />
                        </div>
                        <span className="font-bold whitespace-nowrap" style={{ color: t.ink }}>{h.name}</span>
                      </div>
                    </td>
                    {days.map((d) => (
                      <td key={d} className="text-center py-2 px-1">
                        <button
                          onClick={() => toggleDone(h.id, d)}
                          className="w-7 h-7 rounded-lg inline-flex items-center justify-center transition-transform active:scale-90"
                          style={{ background: h.done[d] ? t.mint : t.surfaceAlt, color: h.done[d] ? "#0F1F1A" : "transparent" }}
                        >
                          {h.done[d] && <Check size={14} />}
                        </button>
                      </td>
                    ))}
                    <td className="text-center py-2 px-2">
                      <span className="inline-flex items-center gap-1 text-xs font-bold" style={{ color: t.amber }}>
                        <Flame size={13} /> {streak(h)}
                      </span>
                    </td>
                    <td className="text-center py-2 px-1">
                      <IconBtn t={t} danger onClick={() => delHabit(h.id)}><Trash2 size={13} /></IconBtn>
                    </td>
                  </tr>
                );
              })}
            </tbody>
          </table>
        </Card>
      )}
    </div>
  );
}

/* ============================================================
   مصاريف ودخل البيت
   ============================================================ */
function HomeView({ t, db, update }) {
  const addExpense = (item) => update((p) => ({ ...p, home: { ...p.home, expenses: [{ id: uid(), date: todayISO(), ...item }, ...p.home.expenses] } }));
  const delExpense = (id) => update((p) => ({ ...p, home: { ...p.home, expenses: p.home.expenses.filter((x) => x.id !== id) } }));
  const addIncome = (item) => update((p) => ({ ...p, home: { ...p.home, income: [{ id: uid(), date: todayISO(), ...item }, ...(p.home.income || [])] } }));
  const delIncome = (id) => update((p) => ({ ...p, home: { ...p.home, income: (p.home.income || []).filter((x) => x.id !== id) } }));

  const monthStr = todayISO().slice(0, 7);
  const monthExp = db.home.expenses.filter((e) => e.date && e.date.startsWith(monthStr)).reduce((s, e) => s + (Number(e.amount) || 0), 0);
  const monthInc = (db.home.income || []).filter((e) => e.date && e.date.startsWith(monthStr)).reduce((s, e) => s + (Number(e.amount) || 0), 0);
  const net = monthInc - monthExp;

  const byCat = {};
  db.home.expenses.filter((e) => e.date && e.date.startsWith(monthStr)).forEach((e) => {
    byCat[e.category || "أخرى"] = (byCat[e.category || "أخرى"] || 0) + (Number(e.amount) || 0);
  });

  return (
    <div>
      <SectionTitle t={t} title="مصاريف ودخل البيت" subtitle="وضوح ماليك يمنحك راحة بال" icon={Wallet} />

      <div className="grid grid-cols-3 gap-3 mb-4">
        <Card t={t} className="p-4 text-center">
          <p className="text-xs mb-1" style={{ color: t.inkSoft }}>دخل الشهر</p>
          <p className="text-lg font-extrabold" style={{ color: t.mint, fontFamily: "Cairo" }}>{fmtMoney(monthInc)}</p>
        </Card>
        <Card t={t} className="p-4 text-center">
          <p className="text-xs mb-1" style={{ color: t.inkSoft }}>مصاريف الشهر</p>
          <p className="text-lg font-extrabold" style={{ color: t.danger, fontFamily: "Cairo" }}>{fmtMoney(monthExp)}</p>
        </Card>
        <Card t={t} className="p-4 text-center">
          <p className="text-xs mb-1" style={{ color: t.inkSoft }}>الصافي</p>
          <p className="text-lg font-extrabold" style={{ color: net >= 0 ? t.mint : t.danger, fontFamily: "Cairo" }}>{fmtMoney(net)}</p>
        </Card>
      </div>

      {Object.keys(byCat).length > 0 && (
        <Card t={t} className="p-5 mb-4">
          <h3 className="font-bold mb-3" style={{ color: t.ink, fontFamily: "Cairo" }}>المصاريف حسب التصنيف</h3>
          <div className="space-y-2">
            {Object.entries(byCat).sort((a, b) => b[1] - a[1]).map(([cat, amt]) => (
              <div key={cat}>
                <div className="flex justify-between mb-1">
                  <span className="text-sm" style={{ color: t.ink }}>{cat}</span>
                  <span className="text-xs" style={{ color: t.inkSoft }}>{fmtMoney(amt)}</span>
                </div>
                <ProgressBar t={t} percent={monthExp ? (amt / monthExp) * 100 : 0} color={t.amber} height={6} />
              </div>
            ))}
          </div>
        </Card>
      )}

      <div className="grid md:grid-cols-2 gap-4">
        <RecordList
          t={t}
          title="المصاريف"
          icon={Wallet}
          items={db.home.expenses}
          onAdd={addExpense}
          onDelete={delExpense}
          emptyHint="أضيفي أول مصروف."
          fields={[
            { key: "title", label: "البند" },
            { key: "amount", label: "المبلغ", type: "number" },
            { key: "category", label: "التصنيف", placeholder: "طعام، فواتير، رشاد، شخصي..." },
            { key: "date", label: "التاريخ", type: "date" },
          ]}
        />
        <RecordList
          t={t}
          title="الدخل"
          icon={TrendingUp}
          items={db.home.income || []}
          onAdd={addIncome}
          onDelete={delIncome}
          emptyHint="أضيفي مصادر الدخل."
          fields={[
            { key: "title", label: "المصدر" },
            { key: "amount", label: "المبلغ", type: "number" },
            { key: "date", label: "التاريخ", type: "date" },
          ]}
        />
      </div>
    </div>
  );
}

/* ============================================================
   الخطط والأهداف
   ============================================================ */
function PlansView({ t, db, update }) {
  const [tab, setTab] = useState("daily");
  const tabs = [
    { id: "daily", label: "يومية" },
    { id: "weekly", label: "أسبوعية" },
    { id: "monthly", label: "شهرية" },
    { id: "yearly", label: "سنوية" },
  ];
  const add = (text) => update((p) => ({ ...p, plans: { ...p.plans, [tab]: [{ id: uid(), text, done: false }, ...p.plans[tab]] } }));
  const toggle = (id) => update((p) => ({ ...p, plans: { ...p.plans, [tab]: p.plans[tab].map((x) => x.id === id ? { ...x, done: !x.done } : x) } }));
  const del = (id) => update((p) => ({ ...p, plans: { ...p.plans, [tab]: p.plans[tab].filter((x) => x.id !== id) } }));
  const list = db.plans[tab];
  const doneCount = list.filter((x) => x.done).length;

  return (
    <div>
      <SectionTitle t={t} title="الخطط والأهداف" subtitle="من اليوم إلى العام — كل خطوة تقرّبك من صورتك الأكبر لحياتك" icon={ClipboardList} />

      <div className="flex gap-2 mb-4 overflow-x-auto pb-1">
        {tabs.map((tb) => (
          <button
            key={tb.id}
            onClick={() => setTab(tb.id)}
            className="px-4 py-2 rounded-full text-sm font-bold whitespace-nowrap transition-colors"
            style={{ background: tab === tb.id ? t.accent : t.surfaceAlt, color: tab === tb.id ? "#fff" : t.inkSoft, fontFamily: "Cairo" }}
          >
            {tb.label}
          </button>
        ))}
      </div>

      <Card t={t} className="p-5">
        <div className="flex items-center justify-between mb-3">
          <span className="text-xs" style={{ color: t.inkSoft }}>{doneCount}/{list.length} مكتملة</span>
          <AddInline t={t} onAdd={add} placeholder="هدف جديد..." />
        </div>
        {list.length === 0 ? (
          <EmptyState t={t} icon={Target} text="أضيفي أهدافك لهذه الفترة." />
        ) : (
          <div className="space-y-2">
            {list.map((it, idx) => (
              <div key={it.id} className="flex items-center gap-3 p-3 rounded-xl border list-item-in" style={{ borderColor: t.border, animationDelay: `${Math.min(idx, 10) * 35}ms` }}>
                <button onClick={() => toggle(it.id)} className="w-6 h-6 rounded-md flex items-center justify-center shrink-0" style={{ background: it.done ? t.mintSoft : t.surfaceAlt, color: it.done ? t.mint : t.inkFaint }}>
                  {it.done && <Check size={14} />}
                </button>
                <span className="flex-1 text-sm" style={{ color: it.done ? t.inkFaint : t.ink, textDecoration: it.done ? "line-through" : "none" }}>{it.text}</span>
                <IconBtn t={t} danger onClick={() => del(it.id)}><Trash2 size={14} /></IconBtn>
              </div>
            ))}
          </div>
        )}
      </Card>
    </div>
  );
}

/* ============================================================
   الإعدادات / النسخ الاحتياطي
   ============================================================ */
function SettingsView({ t, db, exportJSON, importJSON, lastSaved, online }) {
  const fileRef = useRef(null);
  const totalRecords =
    db.dailyTasks.length + db.workTasks.length + db.ideas.length + db.contentPlan.length +
    db.books.length + db.projects.length + db.clients.length + db.learningLog.length +
    db.rashad.needs.length + db.rashad.dailyLessons.length + db.rashad.milestones.length +
    db.home.expenses.length + db.journal.entries.length + db.leisure.activityLog.length;

  return (
    <div>
      <SectionTitle t={t} title="النسخ الاحتياطي" subtitle="بياناتك ملكك وحدك — احفظيها بانتظام" icon={DownloadCloud} />

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center gap-2 mb-4">
          {online ? <Wifi size={16} color={t.mint} /> : <WifiOff size={16} color={t.amber} />}
          <span className="text-sm font-bold" style={{ color: online ? t.mint : t.amber }}>
            {online ? "متصلة بالإنترنت" : "غير متصلة — التطبيق يعمل أوفلاين بشكل كامل"}
          </span>
        </div>
        <div className="flex items-center justify-between flex-wrap gap-3">
          <div>
            <p className="text-sm" style={{ color: t.ink }}>عدد السجلات المخزّنة حاليًا: <strong>{totalRecords}</strong></p>
            <p className="text-xs mt-1" style={{ color: t.inkSoft }}>
              {lastSaved ? `آخر حفظ تلقائي: ${lastSaved.toLocaleTimeString("ar-EG")}` : "لم يُحفظ أي تغيير بعد في هذه الجلسة"}
            </p>
          </div>
          <div className="flex gap-2 flex-wrap">
            <PrimaryBtn t={t} icon={Download} onClick={exportJSON}>تنزيل نسخة احتياطية</PrimaryBtn>
            <GhostBtn t={t} icon={UploadCloud} onClick={() => fileRef.current?.click()}>استعادة نسخة</GhostBtn>
            <input ref={fileRef} type="file" accept="application/json" className="hidden" onChange={(e) => e.target.files[0] && importJSON(e.target.files[0])} />
          </div>
        </div>
      </Card>

      <Card t={t} className="p-5 mb-4">
        <div className="flex items-center gap-2 mb-2">
          <CloudUpload size={16} color={t.gold} />
          <h3 className="font-bold" style={{ color: t.ink, fontFamily: "Cairo" }}>الحفظ أوفلاين وأونلاين</h3>
        </div>
        <p className="text-sm leading-relaxed" style={{ color: t.inkSoft }}>
          كل بياناتك تُحفظ تلقائيًا وفوريًا داخل جهازك (أوفلاين بالكامل) — لا حاجة للإنترنت لاستخدام التطبيق يوميًا.
          لعمل نسخة "أونلاين" آمنة، اضغطي "تنزيل نسخة احتياطية" بشكل دوري وارفعي الملف الناتج إلى مساحتك السحابية
          (آيكلاود، جوجل درايف، أو واتساب لنفسك). عند تغيير الجهاز، استخدمي "استعادة نسخة" لاسترجاع كل بياناتك فورًا.
        </p>
      </Card>

      <Card t={t} className="p-5">
        <h3 className="font-bold mb-2" style={{ color: t.ink, fontFamily: "Cairo" }}>ملاحظة مهمة</h3>
        <p className="text-sm leading-relaxed" style={{ color: t.inkSoft }}>
          هذا التطبيق يخزّن كل بياناتك محليًا داخل متصفح جهازك (بدون خوادم). إن مسحتِ بيانات المتصفح أو بدّلتِ الجهاز
          فستفقدين البيانات ما لم تكوني قد نزّلتِ نسخة احتياطية. يُنصح بتنزيل نسخة احتياطية أسبوعيًا على الأقل.
        </p>
      </Card>
    </div>
  );
}

/* ============================================================
   التطبيق الرئيسي
   ============================================================ */
function App() {
  useFonts();
  const { db, update, status, lastSaved, saving, online, exportJSON, importJSON } = useDB();
  const [active, setActive] = useState("dashboard");
  const [sidebarOpen, setSidebarOpen] = useState(false);
  const [openGroups, setOpenGroups] = useState(() => Object.fromEntries(SECTIONS.map((g) => [g.group, true])));
  const t = PALETTE;

  if (status === "loading" || !db) {
    return (
      <div dir="rtl" className="min-h-screen flex items-center justify-center" style={{ background: PALETTE.bg, fontFamily: "Almarai" }}>
        <div className="flex flex-col items-center gap-3">
          <Sparkles className="spin-slow" size={28} color={PALETTE.accent} />
          <p style={{ color: PALETTE.inkSoft }}>جارِ تحميل عالم مريم…</p>
        </div>
      </div>
    );
  }

  const activeMeta = SECTIONS.flatMap((g) => g.items).find((i) => i.id === active);

  const renderSection = () => {
    const props = { t, db, update };
    switch (active) {
      case "dashboard": return <Dashboard {...props} setActiveSection={setActive} />;
      case "dailytasks":
        return (
          <TaskListView
            {...props}
            dbKey="dailyTasks"
            title="المهام اليومية"
            subtitle="مهامك الشخصية واليومية بأولوية ووضوح"
            icon={CheckSquare}
            domainLabel="المجال"
            domainPlaceholder="مثال: شخصي، منزل، صحة، تطوير ذاتي"
            projectLabel="مرتبطة بـ"
          />
        );
      case "worktasks":
        return (
          <TaskListView
            {...props}
            dbKey="workTasks"
            title="مهام الشغل"
            subtitle="كتابة، تصوير، مونتاج، وكل مهام العمل هنا"
            icon={Briefcase}
            domainLabel="نوع الشغل"
            domainPlaceholder="مثال: كتابة، تصوير، مونتاج، متابعة عملاء"
            projectLabel="المشروع / التعاون"
          />
        );
      case "ideas": return <IdeasView {...props} />;
      case "contentplan": return <ContentPlanView {...props} />;
      case "brand": return <BrandView {...props} />;
      case "projects": return <ProjectsView {...props} />;
      case "clients": return <ClientsView {...props} />;
      case "books": return <BooksView {...props} />;
      case "learning": return <LearningView {...props} />;
      case "deen": return <DeenView {...props} />;
      case "health": return <HealthView {...props} />;
      case "rashad": return <RashadView {...props} />;
      case "leisure": return <LeisureView {...props} />;
      case "journal": return <JournalView {...props} />;
      case "habits": return <HabitsView {...props} />;
      case "home": return <HomeView {...props} />;
      case "plans": return <PlansView {...props} />;
      case "settings": return <SettingsView t={t} db={db} exportJSON={exportJSON} importJSON={importJSON} lastSaved={lastSaved} online={online} />;
      default: return null;
    }
  };

  return (
    <div dir="rtl" className="min-h-screen flex" style={{ background: t.bg, fontFamily: "Almarai", color: t.ink }}>
      <style>{`
        * { box-sizing: border-box; }
        ::-webkit-scrollbar { width: 8px; height: 8px; }
        ::-webkit-scrollbar-thumb { background: ${t.border}; border-radius: 8px; }
        select { -webkit-appearance: none; appearance: none; }
        button:focus-visible, input:focus-visible, textarea:focus-visible, select:focus-visible {
          outline: 2px solid ${t.accent}; outline-offset: 1px;
        }

        @keyframes fadeUp { from { opacity: 0; transform: translateY(8px); } to { opacity: 1; transform: translateY(0); } }
        .fade-up { animation: fadeUp 0.35s ease both; }

        @keyframes listIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }
        .list-item-in { animation: listIn 0.3s ease both; }

        @keyframes slideOpen { from { opacity: 0; transform: translateY(-6px) scaleY(0.96); } to { opacity: 1; transform: translateY(0) scaleY(1); } }
        .slide-open { animation: slideOpen 0.22s ease both; transform-origin: top; }

        @keyframes barGrow { from { width: 0; } to { width: var(--w); } }
        .bar-grow { animation: barGrow 0.7s cubic-bezier(0.22, 1, 0.36, 1) both; }

        @keyframes iconPop { 0% { transform: scale(0.6) rotate(-8deg); opacity: 0; } 100% { transform: scale(1) rotate(0); opacity: 1; } }
        .icon-pop { animation: iconPop 0.4s cubic-bezier(0.34, 1.56, 0.64, 1) both; }

        @keyframes wheelIn { from { opacity: 0; transform: scale(0.85) rotate(-6deg); } to { opacity: 1; transform: scale(1) rotate(0); } }
        .wheel-in { animation: wheelIn 0.6s cubic-bezier(0.22, 1, 0.36, 1) both; }

        @keyframes pulseDot { 0%, 100% { opacity: 1; } 50% { opacity: 0.35; } }
        .pulse-dot { animation: pulseDot 1.6s ease-in-out infinite; }

        @keyframes spinSlow { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
        .spin-slow { animation: spinSlow 2.2s linear infinite; }

        .hover-lift { transition: transform 0.2s ease, box-shadow 0.2s ease; }
        .hover-lift:hover { transform: translateY(-2px); box-shadow: 0 8px 24px -10px rgba(0,0,0,0.5); }

        .shadow-btn { box-shadow: 0 4px 14px -4px rgba(229,104,143,0.45); }

        .focus-glow:focus { border-color: ${t.accent}; box-shadow: 0 0 0 3px ${t.accentSoft}; }

        @media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
      `}</style>

      <aside
        className={`fixed lg:static top-0 bottom-0 right-0 w-72 shrink-0 border-l z-30 transition-transform duration-300 flex flex-col
        ${sidebarOpen ? "translate-x-0" : "translate-x-full lg:translate-x-0"}`}
        style={{ background: t.surface, borderColor: t.border }}
      >
        <div className="p-5 flex items-center gap-3 border-b" style={{ borderColor: t.border }}>
          <div
            className="w-10 h-10 rounded-2xl flex items-center justify-center shrink-0"
            style={{ background: `linear-gradient(135deg, ${t.accent}, ${t.night})` }}
          >
            <span style={{ fontFamily: "Cairo", fontWeight: 900, fontSize: 18, color: "#fff" }}>M</span>
          </div>
          <div>
            <p className="font-extrabold text-sm" style={{ color: t.ink, fontFamily: "Cairo" }}>عالم مريم</p>
            <p className="text-xs" style={{ color: t.inkSoft }}>نظام حياة يومي متكامل</p>
          </div>
        </div>
        <nav className="flex-1 overflow-y-auto p-3 space-y-3">
          {SECTIONS.map((group) => (
            <div key={group.group}>
              <button
                onClick={() => setOpenGroups((g) => ({ ...g, [group.group]: !g[group.group] }))}
                className="w-full flex items-center justify-between px-3 mb-1.5"
              >
                <p className="text-xs font-bold" style={{ color: t.inkSoft }}>{group.group}</p>
                <ChevronDown size={13} style={{ color: t.inkFaint, transform: openGroups[group.group] ? "rotate(0)" : "rotate(-90deg)", transition: "transform 0.2s" }} />
              </button>
              {openGroups[group.group] && (
                <div className="space-y-0.5">
                  {group.items.map((item) => {
                    const Icon = item.icon;
                    const isActive = active === item.id;
                    return (
                      <button
                        key={item.id}
                        onClick={() => { setActive(item.id); setSidebarOpen(false); }}
                        className="w-full flex items-center gap-3 px-3 py-2.5 rounded-xl text-sm font-bold transition-colors"
                        style={{ background: isActive ? t.accentSoft : "transparent", color: isActive ? t.accent : t.inkSoft, fontFamily: "Cairo" }}
                      >
                        <Icon size={17} />
                        {item.label}
                      </button>
                    );
                  })}
                </div>
              )}
            </div>
          ))}
        </nav>
        <div className="p-3 border-t flex items-center justify-between" style={{ borderColor: t.border }}>
          <div className="flex items-center gap-2 px-1 text-xs" style={{ color: t.inkSoft }}>
            <MoonIcon size={14} />
            وضع داكن دائم
          </div>
          <div className="flex items-center gap-1.5 px-1 text-xs" style={{ color: online ? t.mint : t.amber }}>
            {online ? <Wifi size={13} /> : <WifiOff size={13} />}
            {saving ? "جارِ الحفظ…" : online ? "متصلة" : "أوفلاين"}
          </div>
        </div>
      </aside>

      {sidebarOpen && <div className="fixed inset-0 bg-black/40 z-20 lg:hidden" onClick={() => setSidebarOpen(false)} />}

      <main className="flex-1 min-w-0">
        <header className="sticky top-0 z-10 flex items-center justify-between px-4 lg:px-8 py-3 border-b backdrop-blur" style={{ background: t.bg + "E6", borderColor: t.border }}>
          <button className="lg:hidden" onClick={() => setSidebarOpen(true)} style={{ color: t.ink }}>
            <Menu size={22} />
          </button>
          <div className="hidden lg:flex items-center gap-2 text-sm" style={{ color: t.inkSoft }}>
            <HomeIcon size={14} />
            <ChevronLeft size={14} />
            <span style={{ color: t.ink, fontWeight: 700 }}>{activeMeta?.label}</span>
          </div>
          <div className="flex items-center gap-2">
            <span className="text-xs px-3 py-1.5 rounded-full" style={{ background: t.accentSoft, color: t.accent }}>
              {new Date().toLocaleDateString("ar-EG", { weekday: "long" })}
            </span>
          </div>
        </header>
        <div key={active} className="p-4 lg:p-8 max-w-6xl mx-auto fade-up">{renderSection()}</div>
      </main>
    </div>
  );
}

ReactDOM.createRoot(document.getElementById("root")).render(<App />);
</script>
</body>
</html>
