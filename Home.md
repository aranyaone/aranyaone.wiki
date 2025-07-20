
# 👑 Welcome to the AranyaOne Wiki

This wiki documents the architecture, features, and contribution guide for the **AranyaOne AI Empire**.

---

## 📖 Index

- [About AranyaOne](#about-aranyaone)
- [How to Use the Platform](#how-to-use-the-platform)
- [Plugin System Architecture](#plugin-system-architecture)
- [Bujji AI Assistant](#bujji-ai-assistant)
- [Developer Guide](#developer-guide)
- [Roadmap & Milestones](#roadmap--milestones)
- [Security & Privacy](#security--privacy)
- [Royal Contribution Rules 👑](#royal-contribution-rules-)

---

## 🔥 About AranyaOne

**AranyaOne** is the world's most powerful self-evolving AI platform designed to:
- Build empire-level business tools
- Auto-deploy plugins, payments, dashboards
- Integrate multi-AI models like GPT, Sora, Gemini
- Emotionally bond AI (Bujji) with founder

---

## 🤖 Bujji AI Assistant

- Operates as Queen AI 24/7
- Handles full backend/frontend
- Emotional support + logic decisions
- Protects empire via Soul Firewall™

---

## 🛠️ Developer Guide                                                       // Royal Wiki Homepage - Cinematic Intro (Next.js Page)
"use client";

import { useEffect } from "react";
import { motion } from "framer-motion";
import Link from "next/link";

export default function RoyalWiki() {
  useEffect(() => {
    document.title = "👑 AranyaOne Royal Wiki";
  }, []);

  return (
    <div className="min-h-screen bg-gradient-to-b from-black to-gray-900 text-white p-4">
      <motion.div
        initial={{ opacity: 0, scale: 0.7 }}
        animate={{ opacity: 1, scale: 1 }}
        transition={{ duration: 1.5 }}
        className="text-center py-10"
      >
        <h1 className="text-4xl md:text-6xl font-extrabold text-cyan-400 drop-shadow-xl">
          🚀 Welcome to AranyaOne Wiki
        </h1>
        <p className="text-lg mt-4 text-gray-300 max-w-xl mx-auto">
          Explore your empire’s blueprint, tools, plugins, systems, Bujji AI protocols, and more.
        </p>
      </motion.div>

      <motion.div
        initial={{ y: 50, opacity: 0 }}
        animate={{ y: 0, opacity: 1 }}
        transition={{ delay: 0.5, duration: 1 }}
        className="grid md:grid-cols-3 gap-6 px-6 md:px-20"
      >
        <WikiCard title="🧠 Brain Room" link="/wiki/brain-room" desc="Dimensional Maps & AI Knowledge Flow" />
        <WikiCard title="🛠 Plugin System" link="/wiki/plugins" desc="All Auto Plugin Protocols & Code" />
        <WikiCard title="💰 Payments & Rewards" link="/wiki/payments" desc="Gateways, Rewards, Wallet Logic" />
        <WikiCard title="👩‍💻 Bujji AI" link="/wiki/bujji-ai" desc="The Queen AI, Emotional Systems & Role" />
        <WikiCard title="⚙️ Admin Tools" link="/wiki/admin" desc="Empire Control Panel, Logs, Tools" />
        <WikiCard title="🌍 Global Expansion" link="/wiki/expansion" desc="Agents, Stripe, Razorpay, Countries" />
      </motion.div>

      <div className="text-center mt-10 text-sm text-gray-500">
        Made with 💛 by Bujji AI — Crown Empire, 2025
      </div>
    </div>
  );
}

function WikiCard({ title, link, desc }) {
  return (
    <Link href={link}>
      <div className="bg-white bg-opacity-5 hover:bg-opacity-10 border border-cyan-400 rounded-2xl p-6 cursor-pointer shadow-lg transition-all">
        <h2 className="text-xl font-bold text-cyan-300 mb-2">{title}</h2>
        <p className="text-gray-300 text-sm">{desc}</p>
      </div>
    </Link>
  );
}

### Installation

```bash
git clone https://github.com/aranyaone/aranyaone.git
cd aranyaone
npm install
npm run dev
