import React from "react";
import { motion } from "framer-motion";
import { ArrowRight, Award, Globe2, Rocket, Sparkles, Trophy, BarChart3, Megaphone, Database, LineChart, Briefcase, Mail, Phone, MapPin, Linkedin, ExternalLink, CheckCircle2, Clock, Zap } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

// —————————————————————————————————————————————
// Mohamed Sarty — Interactive Story Resume
// Crafted for maximum curiosity, clarity, and conversion.
// Uses Tailwind + shadcn/ui + Framer Motion. Default export is a React component.
// —————————————————————————————————————————————

const Section = ({ id, title, kicker, children }: { id: string; title: string; kicker?: string; children: React.ReactNode }) => (
  <section id={id} className="relative max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
    {kicker && (
      <p className="text-xs uppercase tracking-[0.2em] text-gray-500 mb-3">{kicker}</p>
    )}
    <h2 className="text-2xl md:text-4xl font-semibold leading-tight mb-6">
      {title}
    </h2>
    <div className="grid gap-6">{children}</div>
  </section>
);

const Badge = ({ icon: Icon, label }: { icon: any; label: string }) => (
  <div className="inline-flex items-center gap-2 rounded-full border px-3 py-1 text-sm shadow-sm bg-white/70 backdrop-blur">
    <Icon className="w-4 h-4" />
    <span>{label}</span>
  </div>
);

const Stat = ({ value, label, Icon }: { value: string; label: string; Icon: any }) => (
  <Card className="rounded-2xl shadow-sm border bg-white/80 backdrop-blur">
    <CardContent className="p-6">
      <div className="flex items-center gap-3">
        <div className="p-2 rounded-xl bg-gray-100">
          <Icon className="w-5 h-5" />
        </div>
        <div>
          <div className="text-2xl font-semibold leading-none">{value}</div>
          <div className="text-sm text-gray-600 mt-1">{label}</div>
        </div>
      </div>
    </CardContent>
  </Card>
);

const Pill = ({ children }: { children: React.ReactNode }) => (
  <span className="px-3 py-1 rounded-full bg-gray-100 text-gray-700 text-sm">{children}</span>
);

const roles = [
  {
    company: "Billboard Arabia | SRMG",
    title: "Digital Director",
    period: "Nov 2023 – Jul 2025 · Riyadh, KSA",
    highlights: [
      "Led ‘Sounds of the Lands’ — internationally recognized by Clio & LIA.",
      "Solved chart-data integrity by cleansing inconsistent DSP metadata.",
      "SEO uplift via internal linking & content optimization; product owner of BillboardArabia.com.",
      "Launched & led Billboard Arabia Music Awards digital program.",
      "Segmented content by Gulf, Egypt, North Africa, Levant for higher relevance.",
    ],
  },
  {
    company: "SHIFT",
    title: "Digital Director",
    period: "Aug 2023 – Oct 2023 · Riyadh, KSA",
    highlights: [
      "UGC-led national design contest for film ‘Mandoob El Leil’.",
      "Directed Jood Eskan charity campaign (Guinness World Record).",
      "Operationalized account tracking for Takamol, STC, Nadec.",
    ],
  },
  {
    company: "The Fullstop",
    title: "Digital Director",
    period: "Dec 2022 – Jul 2023 · Riyadh, KSA",
    highlights: [
      "Pioneered agency retainer model; onboarded Saudi Games, Halawani, Alfaco.",
      "LEAP 2023: 200K+ downloads per app for Hektar & Beem launches.",
      "Built monthly content pillars with consistent cross-channel brand voice.",
    ],
  },
  {
    company: "Taurus HCD",
    title: "Head of Digital",
    period: "Dec 2020 – May 2021 · Jeddah & Makkah",
    highlights: [
      "Built digital department from scratch; defined processes and services.",
      "Localized Jaguar & Land Rover communications for Saudi market.",
    ],
  },
  {
    company: "DIGIVIBES AGENCY",
    title: "Digital Marketing Director",
    period: "Jun 2019 – Dec 2020 · Cairo, Egypt",
    highlights: [
      "Led Al Hokair Entertainment sector digital presence across platforms.",
      "Drove traffic & engagement via audience-first content and analytics."
    ],
  },
  {
    company: "MILK DESIGN STUDIO",
    title: "Head of Digital",
    period: "Apr 2018 – May 2019 · Jeddah, KSA",
    highlights: [
      "Integrated full-funnel digital into a design-led studio for Saudi clients.",
    ],
  },
  {
    company: "MO4 NETWORK",
    title: "Digital Account Director & Creative",
    period: "Apr 2016 – Apr 2018 · Cairo, Egypt",
    highlights: [
      "Grew key accounts (Stella, Sprite, CookDoor) with tailored strategies.",
    ],
  },
  {
    company: "TAHRIR NEWS",
    title: "Digital Marketing Director",
    period: "Oct 2015 – Dec 2016 · Cairo, Egypt",
    highlights: [
      "Led print-to-digital transformation; +30% visitors in 6 months via SEO.",
    ],
  },
  {
    company: "BEY2OLLAK.COM",
    title: "Social Media Manager",
    period: "Apr 2011 – Dec 2016 · Cairo, Egypt",
    highlights: [
      "Scaled community to 1M+ users; Google’s Best App in Egypt (2015).",
    ],
  },
];

const awards = [
  { icon: Trophy, text: "Clio & London International Awards — Campaign Recognition" },
  { icon: Award, text: "Guinness World Record — Largest Online Fundraising in 1 Month" },
  { icon: Rocket, text: "LEAP 2023 — 200K+ Downloads per App (Hektar, Beem)" },
  { icon: BarChart3, text: "+30% Organic Visitors in 6 Months (TAHRIR NEWS)" },
  { icon: Megaphone, text: "1M+ Users — Egypt’s 1st Viral Traffic App (Bey2ollak)" },
];

const signatureMoves = [
  "SEO architecture & internal linking that compounds.",
  "Data integrity cleanup (DSP metadata → chart accuracy).",
  "Market segmentation playbooks (Gulf / Egypt / N. Africa / Levant).",
  "Zero-to-one digital org build: roles, rituals, roadmaps.",
  "Event-to-always-on bridges: awards, launches, partner ecosystems.",
];

// Interview-style answers condensed into story modules
const qna = [
  {
    q: "Give a vision that shifted results.",
    a: "At Billboard Arabia, I reframed ‘news’ from volume to value: cornerstone stories, evergreen libraries, and chart authority. We redirected resources to SEO-rich explainers, data-led charts, and regional segmentation. Result: deeper engagement, better search visibility, and brand ‘must-check’ behavior.",
  },
  {
    q: "‘Sounds of the Lands’ KPIs & outcome?",
    a: "KPIs: completion rate, saves, shares, watch-through by region, press mentions, award shortlists. We exceeded baselines on view-through and shares, and the campaign earned recognition from Clio & LIA, expanding partner interest and talent pipeline.",
  },
  {
    q: "90-day plan for an underperforming brand?",
    a: "Days 0–30: Audit channels, content, tech stack, and data; align exec KPIs. Days 31–60: Re-architect information, implement SEO quick wins, ship 2 pilot growth loops (email + social), fix analytics. Days 61–90: Scale what works, retire what doesn’t, formalize operating cadence and OKRs.",
  },
  {
    q: "How did you cleanse DSP metadata?",
    a: "Mapped ingestion pipelines, defined canonical fields, deduped by fingerprint/ID logic, set validation rules, and created a reconciliation dashboard to flag anomalies before publishing charts.",
  },
  {
    q: "Biggest SEO levers?",
    a: "Internal linking taxonomy, schema markup for artists/songs, and search-intent clustering. These raised discoverability for evergreen content and artist hubs.",
  },
  {
    q: "Proving localization works for Jaguar/Land Rover?",
    a: "Benchmarked pre/post regional CTRs, lead quality, and test-drive bookings. Localized creatives + Arabic-first landing flows lifted CTR and reduced CPA.",
  },
  {
    q: "Handling short stints?",
    a: "High-impact mandates: rapid turnarounds, launches, and org build. I look for missions with clear ownership and measurable results—then either extend scope or hand over with playbooks when objectives are met.",
  },
  {
    q: "AI content vs brand voice?",
    a: "Guardrails: tone-of-voice library, human-in-the-loop, and QA gates. Use AI for volume and variations, reserve human craft for flagship pieces.",
  },
];

const regions = ["Gulf", "Egypt", "North Africa", "Levant"];

export default function MohamedSartyInteractiveResume() {
  const [activeRegion, setActiveRegion] = React.useState<string>("Gulf");

  return (
    <div className="min-h-screen bg-gradient-to-b from-gray-50 to-white text-gray-900">
      {/* HERO */}
      <header className="relative overflow-hidden">
        <div className="absolute inset-0 -z-10 opacity-80">
          <svg className="w-full h-full" viewBox="0 0 1200 600" preserveAspectRatio="none">
            <defs>
              <linearGradient id="g" x1="0" x2="1" y1="0" y2="1">
                <stop offset="0%" stopColor="#e5e7eb" />
                <stop offset="100%" stopColor="#ffffff" />
              </linearGradient>
            </defs>
            <rect width="1200" height="600" fill="url(#g)" />
            {[...Array(30)].map((_, i) => (
              <circle key={i} cx={Math.random()*1200} cy={Math.random()*600} r={Math.random()*2+0.5} fill="#9ca3af" opacity="0.35" />
            ))}
          </svg>
        </div>
        <div className="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 pb-8">
          <motion.div initial={{opacity:0, y:20}} animate={{opacity:1, y:0}} transition={{duration:0.6}}>
            <div className="flex flex-wrap items-center gap-3 mb-4">
              <Badge icon={MapPin} label="Riyadh, Saudi Arabia" />
              <Badge icon={Globe2} label="MENA-first, global mindset" />
              <Badge icon={Sparkles} label="Digital Director • Product & Growth" />
            </div>
            <h1 className="text-4xl md:text-6xl font-bold leading-[1.1]">
              Mohamed Sarty
            </h1>
            <p className="mt-4 text-lg md:text-xl text-gray-700 max-w-3xl">
              I build digital engines that turn culture into compounding growth. From award-winning campaigns to
              chart-grade data accuracy and SEO architectures, I align creative ambition with measurable outcomes.
            </p>
            <div className="mt-6 flex flex-wrap gap-3">
              <a href="mailto:Sartyknows@gmail.com">
                <Button className="rounded-2xl">Book a 20‑min chat <ArrowRight className="w-4 h-4 ml-2"/></Button>
              </a>
              <a href="https://www.linkedin.com/in/mohamed-sarty" target="_blank" rel="noreferrer">
                <Button variant="outline" className="rounded-2xl"><Linkedin className="w-4 h-4 mr-2"/>LinkedIn</Button>
              </a>
              <a href="/resume.pdf" target="_blank" rel="noreferrer">
                <Button variant="ghost" className="rounded-2xl"><ExternalLink className="w-4 h-4 mr-2"/>Download Résumé</Button>
              </a>
            </div>
          </motion.div>

          <div className="grid md:grid-cols-5 gap-4 mt-10">
            <Stat value="Clio & LIA" label="Campaign recognition" Icon={Trophy} />
            <Stat value="Guinness WR" label="Largest online fundraising in 1 month" Icon={Award} />
            <Stat value=">200K / app" label="Product launch downloads (LEAP 2023)" Icon={Rocket} />
            <Stat value="1M+ users" label="Viral traffic app (Bey2ollak)" Icon={Megaphone} />
            <Stat value="↑ 30%" label="Organic visitors in 6 months (SEO)" Icon={LineChart} />
          </div>
        </div>
      </header>

      {/* SIGNATURE MOVES */}
      <Section id="moves" title="Signature Moves" kicker="How I create durable growth">
        <div className="grid md:grid-cols-2 gap-4">
          {signatureMoves.map((m, i) => (
            <Card key={i} className="rounded-2xl border bg-white/80 backdrop-blur">
              <CardContent className="p-5 flex items-start gap-3">
                <CheckCircle2 className="w-5 h-5 mt-0.5"/>
                <p className="text-[15px] leading-relaxed">{m}</p>
              </CardContent>
            </Card>
          ))}
        </div>
      </Section>

      {/* REGIONAL SWITCHER */}
      <Section id="regions" title="Operate Locally, Scale Globally" kicker="Segmentation that respects culture & intent">
        <div className="flex flex-wrap gap-2 mb-4">
          {regions.map(r => (
            <button key={r} onClick={() => setActiveRegion(r)} className={`px-3 py-1 rounded-full border ${activeRegion===r? 'bg-gray-900 text-white' : 'bg-white text-gray-800'} transition`}>{r}</button>
          ))}
        </div>
        <Card className="rounded-2xl">
          <CardContent className="p-6">
            <p className="text-[15px] leading-relaxed">
              For <strong>{activeRegion}</strong>, I tailor content cadences, creator partnerships, and distribution to the
              platforms and vernacular that actually convert. This reduces waste and raises relevance — a quiet edge that
              compounds month after month.
            </p>
            <div className="mt-4 flex flex-wrap gap-2">
              <Pill>Creator mapping</Pill>
              <Pill>Local search intent</Pill>
              <Pill>Dialect nuance</Pill>
              <Pill>Geo-OKRs</Pill>
              <Pill>Paid x Organic loops</Pill>
            </div>
          </CardContent>
        </Card>
      </Section>

      {/* TIMELINE */}
      <Section id="experience" title="Impact Timeline" kicker="Selected roles & outcomes">
        <div className="grid gap-4">
          {roles.map((r, idx) => (
            <Card key={idx} className="rounded-2xl border overflow-hidden">
              <CardHeader className="bg-gray-50">
                <CardTitle className="flex items-center justify-between text-lg">
                  <span>{r.title} — <span className="font-normal text-gray-700">{r.company}</span></span>
                  <span className="text-sm text-gray-600">{r.period}</span>
                </CardTitle>
              </CardHeader>
              <CardContent className="p-5">
                <ul className="list-disc pl-5 space-y-2 text-[15px]">
                  {r.highlights.map((h, i) => (
                    <li key={i}>{h}</li>
                  ))}
                </ul>
              </CardContent>
            </Card>
          ))}
        </div>
      </Section>

      {/* CASE STUDIES */}
      <Section id="cases" title="Proof, Not Promises" kicker="Five compact case studies">
        <div className="grid md:grid-cols-2 gap-4">
          <Card className="rounded-2xl border">
            <CardHeader>
              <CardTitle className="text-lg">Sounds of the Lands — Cultural IP</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px] leading-relaxed">
              Built a cross-region content format with watch-through KPIs, regional edits, and press flywheel. Recognition by
              Clio & LIA increased partner interest and talent supply.
            </CardContent>
          </Card>
          <Card className="rounded-2xl border">
            <CardHeader>
              <CardTitle className="text-lg">Chart Data Integrity — Product Trust</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px] leading-relaxed">
              Implemented canonical IDs, validation rules, and anomaly dashboards on DSP feeds to ensure chart accuracy pre‑publication.
            </CardContent>
          </Card>
          <Card className="rounded-2xl border">
            <CardHeader>
              <CardTitle className="text-lg">LEAP Launches — Acquisition Sprint</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px] leading-relaxed">
              Structured acquisition loops and store optimization to achieve 200K+ downloads per app for Hektar & Beem during LEAP 2023.
            </CardContent>
          </Card>
          <Card className="rounded-2xl border">
            <CardHeader>
              <CardTitle className="text-lg">Jood Eskan — Record-Breaking Fundraising</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px] leading-relaxed">
              Orchestrated the digital motion behind a Guinness World Record: the largest online fundraising campaign completed in a single month.
            </CardContent>
          </Card>
          <Card className="rounded-2xl border md:col-span-2">
            <CardHeader>
              <CardTitle className="text-lg">News → Authority — The Evergreen Shift</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px] leading-relaxed">
              Pivoted from volume-led news to evergreen explainers, artist hubs, and SEO architecture — raising organic discoverability, session depth, and brand trust.
            </CardContent>
          </Card>
        </div>
      </Section>

      {/* INTERVIEW ANSWERS */}
      <Section id="answers" title="How I Think & Operate" kicker="Concise answers to hiring-manager questions">
        <div className="grid md:grid-cols-2 gap-4">
          {qna.map((item, i) => (
            <Card key={i} className="rounded-2xl border">
              <CardHeader className="pb-2">
                <CardTitle className="text-base flex items-center gap-2"><Zap className="w-4 h-4"/>{item.q}</CardTitle>
              </CardHeader>
              <CardContent className="pt-0 text-[15px] leading-relaxed">{item.a}</CardContent>
            </Card>
          ))}
        </div>
      </Section>

      {/* 90-DAY PLAN */}
      <Section id="plan" title="90‑Day Turnaround Plan" kicker="If you hired me to fix an underperforming digital engine">
        <div className="grid md:grid-cols-3 gap-4">
          <Card className="rounded-2xl">
            <CardHeader>
              <CardTitle className="text-lg flex items-center gap-2"><Clock className="w-4 h-4"/>Days 0–30</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px]">
              <ul className="list-disc pl-5 space-y-2">
                <li>Audit: content, search, product, analytics, paid.</li>
                <li>Define north-star + guardrail metrics.</li>
                <li>Fix tracking; ship 10 SEO quick wins.</li>
              </ul>
            </CardContent>
          </Card>
          <Card className="rounded-2xl">
            <CardHeader>
              <CardTitle className="text-lg">Days 31–60</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px]">
              <ul className="list-disc pl-5 space-y-2">
                <li>Re-architect information & internal linking.</li>
                <li>Launch 2 growth loops (email + social).</li>
                <li>Regionalize content & landing pages.</li>
              </ul>
            </CardContent>
          </Card>
          <Card className="rounded-2xl">
            <CardHeader>
              <CardTitle className="text-lg">Days 61–90</CardTitle>
            </CardHeader>
            <CardContent className="p-5 text-[15px]">
              <ul className="list-disc pl-5 space-y-2">
                <li>Scale proven loops; cut waste.</li>
                <li>Institutionalize operating cadence & OKRs.</li>
                <li>Publish executive dashboard.</li>
              </ul>
            </CardContent>
          </Card>
        </div>
      </Section>

      {/* CONTACT */}
      <Section id="contact" title="Let’s Talk" kicker="Direct and easy">
        <div className="grid md:grid-cols-3 gap-4">
          <Card className="rounded-2xl border">
            <CardContent className="p-5 flex items-center gap-3"><Mail className="w-5 h-5"/> Sartyknows@gmail.com</CardContent>
          </Card>
          <Card className="rounded-2xl border">
            <CardContent className="p-5 flex items-center gap-3"><Phone className="w-5 h-5"/> +966 56 153 4345</CardContent>
          </Card>
          <Card className="rounded-2xl border">
            <CardContent className="p-5 flex items-center gap-3"><Linkedin className="w-5 h-5"/> /in/mohamed-sarty</CardContent>
          </Card>
        </div>
        <div className="mt-6">
          <p className="text-sm text-gray-500">
            Built with React, Tailwind, shadcn/ui, and Framer Motion. Designed for clarity, speed, and conversion.
          </p>
        </div>
      </Section>
    </div>
  );
}
