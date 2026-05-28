In this project, let's build a **Login App** by applying the concepts we have learned till now.

### Refer to the image below:

<br/>
<div style="text-align: center;">
<img src="https://assets.ccbp.in/frontend/content/react-js/login-app-output.gif" alt="login-app-output" style="max-width:70%;box-shadow:0 2.8px 2.2px rgba(0, 0, 0, 0.12)">
</div>
<br/>

### Design Files

<details>
<summary>Click to view</summary>

- [Extra Small (Size < 576px), Small (Size >= 576px)](https://assets.ccbp.in/frontend/content/react-js/login-sm-output.png)
- [Medium (Size >= 768px), Large (Size >= 992px) and Extra Large (Size >= 1200px)](https://assets.ccbp.in/frontend/content/react-js/login-lg-output.png)

</details>

# Login Application

A state-driven, component-isolated React web application designed to demonstrate secure client-side user session toggling using conditional rendering techniques. Built as a core component assignment within the NxtWave frontend training suite.

---

## 🎯 Project Objectives

- **Conditional UI Rendering:** Toggle structural interface layouts smoothly based on an atomic state value without relying on complex external routing systems.
- **Component Modularization:** Architect a clean segregation of concerns by breaking down a monolithic layout into four isolated, targetable functional layers.
- **State and Event Lifecycles:** Bubble event handlers from stateless child components back up to a stateful wrapper component to trigger instantaneous React DOM updates.

---

## 🏗️ Structural Architecture & Component Breakdown

The application workspace layout strictly avoids inline component rendering, relying instead on clean structural delegation inside the `src/components/` path:

```text
src/
└── components/
    ├── Home/
    │   ├── index.js      # Stateful Parent Container managing global session tracking
    │   └── index.css     # Master canvas layout featuring deep angular linear-gradients
    ├── Message/
    │   ├── index.js      # Functional stateless text view evaluating heading changes
    │   └── index.css     # Typography scales with responsive mobile breakpoints
    ├── Login/
    │   ├── index.js      # Interactive Action component handling login initializations
    │   └── index.css     # Isolated element design specifications for authentication buttons
    └── Logout/
        ├── index.js      # Interactive Action component handling logout callbacks
        └── index.css     # Isolated element design specifications for termination buttons



Flow Separation
Unauthenticated View: Renders the <Message /> reading Please Login alongside a functional <Login /> button.

Authenticated View: Instantly triggers an alternative state layer rendering the <Message /> reading Welcome User paired with a functional <Logout /> action item.

🛠️ Tech Stack & Styling Palette
Core Engine: React.js (Class-Based Lifecycle Methods & State Management)

Styling Architecture: CSS3 (Isolated Component Styles sheets, Flexbox, Fluid Typography)

Color Token System:

Dark Slate Blue (Main Gradient top): #2b2c49

Lavender Violet (Main Gradient bottom): #b5b9ff

Core Canvas Background: #f8fafc

Text Shadow Accent Tone: #303150

Bright Contrast White: #ffffff

💻 Setup, Verification & Testing Lifecycle
Ensure your workstation node modules match the underlying build specifications with these sequential commands:

1. Dependency Tree Generation
Install the exact versions of standard framework scripts and packages mapped to your development environment:

Bash
npm install
2. Live Runtime Validation
Spin up the fast-refresh development engine to preview, interact, and test click events directly across your local browser viewports:

Bash
npm start
