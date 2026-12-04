/* Joebz — standalone front-end navigation
   This conversion is based on the saved Base44 page. Server/database workflows
   are not included in the supplied ZIP and are intentionally not simulated. */
(() => {
  "use strict";
  const routeNames = {
    "/": "Dashboard",
    "/businesses": "Businesses",
    "/chart-of-accounts": "Chart of Accounts",
    "/journal-entries": "Journal Entries",
    "/parties": "Parties",
    "/inventory": "Inventory",
    "/locations": "Locations",
    "/transfers": "Stock Transfers",
    "/sales-quotes": "Sales Quotes",
    "/sales-orders": "Sales Orders",
    "/pos": "Point of Sale",
    "/receivables": "Receivables",
    "/purchase-orders": "Purchase Orders",
    "/payables": "Payables",
    "/expenses": "Expenses",
    "/projects": "Projects",
    "/payroll": "Payroll",
    "/journal-book": "Journal Book",
    "/ledger": "Ledger",
    "/financial-statements": "Financial Statements",
    "/reports": "Reports",
    "/user-access": "User Access",
    "/admin": "Admin & Hosting"
  };

  const root = document.getElementById("root");
  const main = root && root.querySelector("main");
  const sidebar = root && root.querySelector("aside");
  if (!root || !main) return;
  const dashboardHTML = main.innerHTML;

  function currentRoute() {
    const path = location.hash.replace(/^#/, "");
    return path || "/";
  }

  function setActiveLink(route) {
    root.querySelectorAll("aside nav a[data-route]").forEach(link => {
      const active = link.dataset.route === route;
      link.classList.toggle("bg-emerald-500/15", active);
      link.classList.toggle("text-emerald-400", active);
      link.classList.toggle("font-medium", active);
      link.classList.toggle("text-slate-300", !active);
      link.classList.toggle("hover:bg-slate-800", !active);
      link.classList.toggle("hover:text-white", !active);
    });
  }

  function moduleView(route) {
    const name = routeNames[route] || "Page";
    return `
      <div class="joebz-module">
        <div class="flex flex-wrap items-center justify-between gap-3 mb-6">
          <div>
            <p class="text-xs uppercase tracking-widest text-slate-400 mb-1">Joebz / Module</p>
            <h2 class="text-2xl font-bold text-slate-800">${escapeHTML(name)}</h2>
            <p class="text-sm text-slate-500 mt-1">Joebz Computer Sales and Services</p>
          </div>
          <a href="#/" class="inline-flex items-center rounded-lg bg-emerald-600 px-4 py-2 text-sm font-medium text-white hover:bg-emerald-700">Back to Dashboard</a>
        </div>
        <div class="joebz-notice mb-5">
          This module's original live data and server-side actions were not included in the uploaded ZIP. This is a local front-end reconstruction; connect a backend before using it for actual accounting records.
        </div>
        <div class="joebz-module-card">
          <h3 class="font-semibold text-slate-800 mb-2">${escapeHTML(name)}</h3>
          <p class="joebz-empty">The navigation is ready. The original Base44 database, login permissions, and create/update/delete operations must be reconnected or rebuilt to make this module operational.</p>
        </div>
      </div>`;
  }


  function adminView() {
    let saved = {};
    try { saved = JSON.parse(localStorage.getItem("joebz-host-settings") || "{}"); } catch (_) {}
    const base44 = saved.base44 || "https://preview--pfrs-ledger-prime.base44.app/";
    const github = saved.github || "";
    const githubRepo = saved.githubRepo || "";
    const active = saved.active || "github";
    return `
      <div class="joebz-module">
        <div class="mb-6">
          <p class="text-xs uppercase tracking-widest text-slate-400 mb-1">Joebz / Administration</p>
          <h2 class="text-2xl font-bold text-slate-800">Admin & Hosting</h2>
          <p class="text-sm text-slate-500 mt-1">Manage the Base44 and GitHub deployment addresses for Joebz</p>
        </div>
        <div class="joebz-notice mb-5">
          These settings save in this browser only. This panel does not publish code, synchronize databases, or grant administrator access on Base44 or GitHub. Configure each platform's access and deployment separately.
        </div>
        <form id="joebz-host-form" class="joebz-module-card">
          <h3 class="font-semibold text-slate-800 mb-4">Hosting connections</h3>
          <label class="joebz-field-label" for="joebz-base44-url">Base44 website URL</label>
          <input class="joebz-field" id="joebz-base44-url" type="url" placeholder="https://your-app.base44.app" value="${escapeHTML(base44)}">
          <p class="text-xs text-slate-500 mb-4">Your existing Base44 deployment or preview URL.</p>
          <label class="joebz-field-label" for="joebz-github-repo-url">GitHub repository / Admin URL</label>
          <input class="joebz-field" id="joebz-github-repo-url" type="url" placeholder="https://github.com/username/repository" value="${escapeHTML(githubRepo)}">
          <p class="text-xs text-slate-500 mb-4">Repository address where you manage code, settings, and GitHub Pages deployment.</p>
          <label class="joebz-field-label" for="joebz-github-url">GitHub Pages website URL</label>
          <input class="joebz-field" id="joebz-github-url" type="url" placeholder="https://username.github.io/repository/" value="${escapeHTML(github)}">
          <p class="text-xs text-slate-500 mb-4">Published public website address.</p>
          <label class="joebz-field-label" for="joebz-active-host">Preferred website link</label>
          <select class="joebz-field" id="joebz-active-host">
            <option value="github" ${active === "github" ? "selected" : ""}>GitHub Pages</option>
            <option value="base44" ${active === "base44" ? "selected" : ""}>Base44</option>
          </select>
          <div class="flex flex-wrap gap-2 mt-5">
            <button class="joebz-primary-button" type="submit">Save hosting settings</button>
            <button class="joebz-secondary-button" type="button" id="joebz-reset-hosts">Reset</button>
          </div>
          <p id="joebz-host-status" class="text-sm mt-3" role="status" aria-live="polite"></p>
        </form>
        <div class="grid md:grid-cols-2 gap-4 mt-5">
          <section class="joebz-module-card">
            <h3 class="font-semibold text-slate-800 mb-2">Base44 Admin / App</h3>
            <p class="text-sm text-slate-500 mb-4">Open your Base44 app to manage its project, data, and platform settings using your Base44 account.</p>
            <button type="button" class="joebz-secondary-button" id="joebz-open-base44">Open Base44</button>
          </section>
          <section class="joebz-module-card">
            <h3 class="font-semibold text-slate-800 mb-2">GitHub Repository / Pages</h3>
            <p class="text-sm text-slate-500 mb-4">Open your GitHub site or repository to manage source code and deployment using your GitHub account.</p>
            <div class="flex flex-wrap gap-2">
              <button type="button" class="joebz-secondary-button" id="joebz-open-github-repo">Open GitHub Admin</button>
              <button type="button" class="joebz-secondary-button" id="joebz-open-github">Open GitHub Site</button>
            </div>
          </section>
        </div>
        <div class="joebz-module-card mt-5">
          <h3 class="font-semibold text-slate-800 mb-2">How dual hosting works</h3>
          <ul class="joebz-help-list">
            <li><strong>Base44:</strong> Your Base44 app remains hosted and administered in Base44.</li>
            <li><strong>GitHub Pages:</strong> Your static website is hosted from the GitHub repository.</li>
            <li><strong>One shared admin/data system:</strong> Requires a shared backend/API and authentication configured separately. Two website URLs alone do not synchronize records or user roles.</li>
          </ul>
        </div>
      </div>`;
  }

  function safeOpen(url) {
    try {
      const parsed = new URL(url);
      if (!["http:", "https:"].includes(parsed.protocol)) throw new Error("Invalid URL");
      window.open(parsed.href, "_blank", "noopener,noreferrer");
    } catch (_) {
      alert("Please enter a valid http:// or https:// website URL and save it first.");
    }
  }

  function escapeHTML(value) {
    return String(value).replace(/[&<>"']/g, ch => ({
      "&":"&amp;", "<":"&lt;", ">":"&gt;", '"':"&quot;", "'":"&#39;"
    })[ch]);
  }

  function render() {
    const route = currentRoute();
    main.innerHTML = route === "/" ? dashboardHTML : (route === "/admin" ? adminView() : moduleView(route));
    setActiveLink(route);
    const title = routeNames[route] || "Joebz";
    document.title = `${title} | Joebz Computer Sales and Services`;
    closeMobileMenu();
  }

  function closeMobileMenu() {
    if (sidebar) sidebar.classList.remove("joebz-sidebar-open");
    const backdrop = document.querySelector(".joebz-mobile-backdrop");
    if (backdrop) backdrop.remove();
  }


  root.addEventListener("submit", event => {
    if (event.target && event.target.id === "joebz-host-form") {
      event.preventDefault();
      const settings = {
        base44: document.getElementById("joebz-base44-url").value.trim(),
        github: document.getElementById("joebz-github-url").value.trim(),
        githubRepo: document.getElementById("joebz-github-repo-url").value.trim(),
        active: document.getElementById("joebz-active-host").value
      };
      try {
        localStorage.setItem("joebz-host-settings", JSON.stringify(settings));
        const status = document.getElementById("joebz-host-status");
        if (status) status.textContent = "Hosting settings saved in this browser.";
      } catch (_) {
        alert("Could not save settings in this browser.");
      }
    }
  });

  root.addEventListener("click", event => {
    if (event.target.closest("#joebz-open-base44")) {
      const value = document.getElementById("joebz-base44-url")?.value.trim();
      safeOpen(value || "https://preview--pfrs-ledger-prime.base44.app/");
      return;
    }
    if (event.target.closest("#joebz-open-github-repo")) {
      const value = document.getElementById("joebz-github-repo-url")?.value.trim();
      if (!value) { alert("Enter your GitHub repository URL and save the settings first."); return; }
      safeOpen(value);
      return;
    }
    if (event.target.closest("#joebz-open-github")) {
      const value = document.getElementById("joebz-github-url")?.value.trim();
      if (!value) { alert("Enter your GitHub Pages URL and save the settings first."); return; }
      safeOpen(value);
      return;
    }
    if (event.target.closest("#joebz-reset-hosts")) {
      localStorage.removeItem("joebz-host-settings");
      render();
      return;
    }

    const link = event.target.closest("a[data-route]");
    if (link) {
      const route = link.dataset.route;
      if (route) {
        event.preventDefault();
        location.hash = route === "/" ? "#/" : `#${route}`;
      }
      return;
    }
    const menuButton = event.target.closest("header button");
    if (menuButton && sidebar) {
      sidebar.classList.add("joebz-sidebar-open");
      if (!document.querySelector(".joebz-mobile-backdrop")) {
        const backdrop = document.createElement("div");
        backdrop.className = "joebz-mobile-backdrop";
        backdrop.addEventListener("click", closeMobileMenu);
        root.appendChild(backdrop);
      }
    }
  });

  window.addEventListener("hashchange", render);
  render();
})();
