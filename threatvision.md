<div align="center">
  <h1>🛡️ ThreatVision</h1>
  <h3>OMNI-RECON // QUANTUM SHIELD: Tactical Cyber Reconnaissance & Neural Mitigation Platform</h3>
  <br />
</div>

## 📖 The Vision

We often say, "Data is the lifeblood of the modern world." But how vulnerable is this lifeblood? Today, security analysts are essentially fighting in the dark. With the rise of automated botnets, AI-driven malware, and targeted intrusions, an admin doesn't know whether to trust a network request or completely pull the plug on the server.

ThreatVision is the solution. It is not just another dashboard; it is a security analyst's ultimate ally. We have integrated real-time node monitoring, geographic threat tracing, and advanced Artificial Intelligence into a single, seamless ecosystem to provide real-time, actionable intelligence.

If our technology cannot adapt as fast as the attackers, then that technology is incomplete. ThreatVision protects the digital foundations that keep our hospitals, banks, and society running safely.

---

## 🚀 Core Innovations

ThreatVision does three things that redefine cyber defense:

### 1. Live Intrusion Tracking (Hyper-Local Threat Intel)
It doesn't just show you generic alerts. It pinpoints the exact IP, geolocation, and protocol of the attacker targeting your specific infrastructure. It gives you the "who" and "where" in real-time, allowing you to trace the threat before the breach is completed.

### 2. AI Neural Forensics (Payload Decoding)
When malware is intercepted, our Neural Forensic Agent analyzes it instantly. Instead of a human spending hours reverse-engineering hex codes and binaries, our AI breaks it down into plain, comprehensible language. It tells you exactly what the malware is trying to do, so even a junior analyst can understand it immediately.

### 3. Critical Countermeasure Sanction (The Shield)
We have built a direct response mechanism. If our system detects a critical threat, the analyst doesn't need to write complex firewall scripts. With a single click, they can deploy a Countermeasure Sanction. It automatically deploys firewall rejections and isolates the compromised node. No delays, no complex syntax. Just immediate, decisive action.

---

## 🛠 Tech Stack (Tactical Core)

- **Frontend Command:** React 18+ (Functional Components, Vite, Framer Motion)
- **Styles:** Tailwind CSS (Utility-First), Lucide React (Tactical Icons), Recharts
- **Backend / Integration:** Node.js, Express (V8 Engine) server layer
- **Intelligence CPU:** Groq (Llama-3) / Google Gemini API (Neural Proxy Architecture)
- **Signal Tracking / External Services:** Geo-IP mapping mechanisms (Simulated / Proxied)

---

## ⚙️ Getting Started & Installation

### Prerequisites
- Node.js (v18 or higher recommended)
- API Keys: 
  - **Groq API Key** (for Llama-based AI models) 
  - **Gemini API Key** (Alternatively, for Gemini models)

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Environment Variables:**
   Rename `.env.example` to `.env.local` or `.env` and fill in your API credentials:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
   *(Note: The server defaults to Groq using the `llama-3.3-70b-versatile` model, but supports Gemini natively via settings).*

3. **Run the Application:**
   ```bash
   npm run dev
   ```
   *The Express server will boot on port 3000 and serve the Vite frontend development environment.*

---

## 🏗️ System Architecture (Neural Proxy Workflow)

```text
┌──────────────────────────────────────────────────────────┐
│                     HUD (Client Layer)                   │
│      Recharts Visuals + Tailwind CSS + Framer Motion     │
└──────────────┬───────────────────────────────────────────┘
               │ (Secure Signal Tunnel)
               ▼
┌──────────────────────────────────────────────────────────┐
│                 NEURAL BRIDGE (Server Layer)             │
│                                                          │
│  ┌──────────────────────────┐  ┌──────────────────────┐  │
│  │    AI Analysis Proxy     │  │   Playbook Service   │  │
│  │ (Groq / Gemini)          │  │ (Block / Blacklist)  │  │
│  └──────────────────────────┘  └──────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

## 🔮 Future Enhancements

*   **DDoS Simulation & Stress Testing:** Allow admins to safely simulate load attacks against their own nodes to test infrastructure resilience.
*   **Predictive Threat Modeling:** Use predictive AI models to forecast impending attacks based on global trends before they reach the local network.
*   **Advanced Honeypot Deployments:** Automatically deploy shadow servers to trap attackers and analyze their behavior in a secure sandbox.
*   **Mobile App Companion:** A React Native mobile app for on-the-go alert triage.

---

<div align="center">
  <b>Stand with us. Secure the network, secure the future.</b>
</div>
