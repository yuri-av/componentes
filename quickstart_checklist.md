# Lista para arrancar (Quickstart Checklist)

- Original: https://21st.dev/@ham7a311/components/quickstart-checklist
- Código tomado del repositorio del autor: https://github.com/ham7a311/vitrine/tree/55eee38a4dc0ab1e4f6dc0133ea02c9a67462f1e
- Dependencias: ninguna
- Licencia: MIT (texto al final)

## `src/registry/sections/quickstart-checklist/QuickstartChecklist.tsx`

```tsx
"use client";
import { useEffect, useId, useRef, useState, type CSSProperties, type ReactNode } from "react";
import "./quickstart-checklist.css";

export type QuickstartStep = {
  id: string;
  title: string;
  body: ReactNode;
  /** A primary action for this step, e.g. opening a dialog. */
  action?: { label: string; onClick: () => void };
};
export type QuickstartChecklistProps = {
  title?: string;
  steps: QuickstartStep[];
  /** Remember finished steps across visits under this key. */
  storageKey?: string;
  onComplete?: () => void;
  theme?: "light" | "dark";
  className?: string;
};

/**
 * Quickstart Checklist
 * Onboarding as a short stack of numbered cards. The next unfinished step is
 * open; marking it done stamps it, folds it away and opens the one after.
 * A segmented bar keeps count.
 */
export function QuickstartChecklist({ title = "Get set up", steps, storageKey, onComplete, theme = "light", className = "" }: QuickstartChecklistProps) {
  const id = useId();
  const [done, setDone] = useState<string[]>([]);
  const [open, setOpen] = useState<string | null>(steps[0]?.id ?? null);
  const heads = useRef(new Map<string, HTMLButtonElement>());
  const reported = useRef(false);

  useEffect(() => {
    if (!storageKey) return;
    try {
      const saved = JSON.parse(localStorage.getItem(storageKey) ?? "[]");
      if (Array.isArray(saved)) {
        const valid = saved.filter((s) => steps.some((x) => x.id === s));
        setDone(valid);
        setOpen(steps.find((s) => !valid.includes(s.id))?.id ?? null);
        reported.current = valid.length === steps.length;
      }
    } catch { /* storage unavailable or corrupt */ }
  }, [storageKey, steps]);

  const save = (next: string[]) => {
    setDone(next);
    if (storageKey) try { localStorage.setItem(storageKey, JSON.stringify(next)); } catch { /* storage unavailable */ }
    if (next.length === steps.length && !reported.current) { reported.current = true; onComplete?.(); }
    if (next.length < steps.length) reported.current = false;
  };
  const finish = (stepId: string) => {
    const next = [...done.filter((d) => d !== stepId), stepId];
    save(next);
    const following = steps.find((s) => !next.includes(s.id));
    setOpen(following?.id ?? null);
    requestAnimationFrame(() => heads.current.get(following?.id ?? stepId)?.focus());
  };
  const undo = (stepId: string) => { save(done.filter((d) => d !== stepId)); setOpen(stepId); };

  const count = done.length;
  return (
    <section className={`qstart qstart--${theme} ${className}`} aria-labelledby={`${id}-title`}>
      <header className="qstart__head">
        <h3 id={`${id}-title`} className="qstart__title">{title}</h3>
        <p className="qstart__count" aria-live="polite">{count === steps.length ? "All done" : `${count} of ${steps.length} done`}</p>
      </header>
      <div className="qstart__bar" role="progressbar" aria-label="Setup progress" aria-valuemin={0} aria-valuemax={steps.length} aria-valuenow={count} style={{ "--n": steps.length } as CSSProperties}>
        {steps.map((s) => <span key={s.id} data-done={done.includes(s.id) || undefined} />)}
      </div>
      <ol className="qstart__steps">
        {steps.map((step, i) => {
          const isDone = done.includes(step.id);
          const isOpen = open === step.id;
          return (
            <li key={step.id} className="qstart__step" data-done={isDone || undefined} data-open={isOpen || undefined}>
              <h4 className="qstart__step-head">
                <button
                  ref={(el) => { if (el) heads.current.set(step.id, el); else heads.current.delete(step.id); }}
                  type="button"
                  aria-expanded={isOpen}
                  aria-controls={`${id}-${step.id}`}
                  onClick={() => setOpen(isOpen ? null : step.id)}
                >
                  <span className="qstart__num" aria-hidden="true">{isDone ? "✓" : String(i + 1).padStart(2, "0")}</span>
                  <span className="qstart__name">{step.title}</span>
                  {isDone && <span className="qstart__stamp">Done</span>}
                  <svg className="qstart__chev" viewBox="0 0 16 16" aria-hidden="true"><path d="M4 6l4 4 4-4" /></svg>
                </button>
              </h4>
              <div id={`${id}-${step.id}`} className="qstart__body" hidden={!isOpen}>
                <div className="qstart__copy">{step.body}</div>
                <div className="qstart__actions">
                  {step.action && <button type="button" className="qstart__btn qstart__btn--primary" onClick={step.action.onClick}>{step.action.label}</button>}
                  {isDone
                    ? <button type="button" className="qstart__btn" onClick={() => undo(step.id)}>Mark as not done</button>
                    : <button type="button" className="qstart__btn" onClick={() => finish(step.id)}>Mark as done</button>}
                </div>
              </div>
            </li>
          );
        })}
      </ol>
    </section>
  );
}
```

## `src/registry/sections/quickstart-checklist/quickstart-checklist.css`

```css
/* Quickstart Checklist — numbered onboarding cards with a segmented bar. */
.qstart {
  --qs-page: #f4efea;
  --qs-paper: #ffffff;
  --qs-ink: #383838;
  --qs-muted: #6f6a64;
  --qs-faint: #a39e97;
  --qs-line: #383838;
  --qs-shadow: #383838;
  --qs-yellow: #ffde00;
  --qs-sky: #6fc2ff;
  --qs-teal: #16aa98;
  --qs-done-bg: #eaf6f3;
  box-sizing: border-box;
  container-type: inline-size;
  width: 100%;
  color: var(--qs-ink);
  font: 300 15px/1.55 "Inter", ui-sans-serif, system-ui, sans-serif;
}
.qstart--dark {
  --qs-page: #1f1f1f;
  --qs-paper: #2a2927;
  --qs-ink: #f4efea;
  --qs-muted: #b9b2a9;
  --qs-faint: #7d776f;
  --qs-line: #f4efea;
  --qs-shadow: #000000;
  --qs-done-bg: #23332f;
}
.qstart *, .qstart *::before, .qstart *::after { box-sizing: border-box; }

.qstart__head { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: 8px; margin-bottom: 12px; }
.qstart__title { margin: 0; font: 500 clamp(22px, 5cqi, 28px)/1.15 "DM Mono", "JetBrains Mono", ui-monospace, monospace; text-transform: uppercase; letter-spacing: -0.01em; }
.qstart__count { margin: 0; font: 500 12px "DM Mono", ui-monospace, monospace; text-transform: uppercase; letter-spacing: 0.04em; color: var(--qs-muted); }
.qstart__bar { display: grid; grid-template-columns: repeat(var(--n), 1fr); gap: 6px; margin-bottom: 20px; }
.qstart__bar span { height: 12px; border: 2px solid var(--qs-line); background: var(--qs-paper); transition: background-color 260ms cubic-bezier(.2,.8,.2,1); }
.qstart__bar span[data-done] { background: var(--qs-teal); }

.qstart__steps { list-style: none; margin: 0; padding: 0; display: grid; gap: 12px; }
.qstart__step { border: 2px solid var(--qs-line); border-radius: 2px; background: var(--qs-paper); transition: box-shadow 160ms cubic-bezier(.2,.8,.2,1), transform 160ms cubic-bezier(.2,.8,.2,1); }
.qstart__step[data-open] { box-shadow: 4px 4px 0 var(--qs-shadow); transform: translate(-2px, -2px); }
.qstart__step[data-done]:not([data-open]) { background: var(--qs-done-bg); }
.qstart__step-head { margin: 0; }
.qstart__step-head button {
  display: flex; align-items: center; gap: 12px; width: 100%; min-height: 56px; padding: 10px 14px;
  border: 0; background: transparent; color: inherit; font: inherit; text-align: left; cursor: pointer;
}
.qstart__num { display: grid; place-items: center; flex: none; width: 34px; height: 30px; border: 2px solid var(--qs-line); background: var(--qs-yellow); color: #383838; font: 500 13px/1 "DM Mono", ui-monospace, monospace; }
.qstart__step[data-done] .qstart__num { background: var(--qs-teal); color: #fff; }
.qstart__name { flex: 1; min-width: 0; font-size: 16px; font-weight: 500; }
.qstart__step[data-done] .qstart__name { color: var(--qs-muted); text-decoration: line-through; text-decoration-thickness: 1.5px; }
.qstart__stamp {
  padding: 2px 6px; border: 2px solid var(--qs-teal); color: var(--qs-teal); transform: rotate(-4deg);
  font: 500 11px/1.2 "DM Mono", ui-monospace, monospace; letter-spacing: 0.1em; text-transform: uppercase;
  animation: qstart-stamp 320ms cubic-bezier(.34,1.56,.64,1);
}
.qstart__chev { width: 16px; height: 16px; flex: none; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; transition: transform 160ms cubic-bezier(.2,.8,.2,1); }
.qstart__step[data-open] .qstart__chev { transform: rotate(180deg); }
.qstart__body { padding: 0 14px 16px 60px; }
.qstart__body[hidden] { display: none; }
.qstart__copy { color: var(--qs-muted); }
.qstart__copy p { margin: 0 0 8px; }
.qstart__copy code { padding: 1px 5px; border: 1.5px solid var(--qs-faint); font: 13px "DM Mono", ui-monospace, monospace; color: var(--qs-ink); }
.qstart__actions { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.qstart__btn {
  min-height: 38px; padding: 0 14px; border: 2px solid var(--qs-line); border-radius: 2px; background: var(--qs-paper); color: var(--qs-ink); cursor: pointer;
  font: 500 12px/1 "DM Mono", ui-monospace, monospace; letter-spacing: 0.03em; text-transform: uppercase;
  transition: transform 120ms cubic-bezier(.2,.8,.2,1), box-shadow 120ms cubic-bezier(.2,.8,.2,1);
}
.qstart__btn--primary { background: var(--qs-sky); color: #383838; }
.qstart__btn:hover { transform: translate(-2px, -2px); box-shadow: 2px 2px 0 var(--qs-shadow); }
.qstart__btn:active { transform: none; box-shadow: none; }
.qstart button:focus-visible { outline: 2px solid var(--qs-sky); outline-offset: 2px; }

@container (max-width: 28rem) { .qstart__body { padding-left: 14px; } }
@keyframes qstart-stamp { from { opacity: 0; transform: rotate(-4deg) scale(1.6); } }
@media (prefers-reduced-motion: reduce) {
  .qstart__step, .qstart__chev, .qstart__btn, .qstart__bar span { transition: none; }
  .qstart__step[data-open] { transform: none; }
  .qstart__stamp { animation: none; }
}
```

## `src/registry/sections/quickstart-checklist/demo.tsx`

```tsx
"use client";
import { useState } from "react";
import { QuickstartChecklist } from "./QuickstartChecklist";

export default function Demo({ variant = "light" }: { variant?: string }) {
  const dark = variant === "dark";
  const [note, setNote] = useState("");
  const say = (text: string) => () => setNote(`Demo · ${text}`);
  return (
    <div className={`flex min-h-full w-full justify-center px-4 py-12 sm:px-8 ${dark ? "bg-[#1f1f1f]" : "bg-[#f4efea]"}`}>
      <div className="w-full max-w-[40rem]">
        <QuickstartChecklist
          title="Get Wally running"
          theme={dark ? "dark" : "light"}
          onComplete={say("all steps finished")}
          steps={[
            { id: "token", title: "Create an access token", body: <p>Tokens let your notebooks and scripts reach the Muscat workspace. Keep it out of version control.</p>, action: { label: "Create token", onClick: say("would open the token dialog") } },
            { id: "load", title: "Load your first file", body: <p>Drop a CSV or Parquet file, or attach a public bucket. Types are inferred; you can change them before the table is made.</p>, action: { label: "Upload data", onClick: say("would open the importer") } },
            { id: "query", title: "Run a query", body: <p>Open a notebook and try <code>SELECT count(*) FROM rides</code>. Results stay in your workspace.</p>, action: { label: "Open notebook", onClick: say("would open a notebook") } },
            { id: "invite", title: "Invite a teammate", body: <p>Share the workspace with read or edit access. Invites expire after seven days.</p> },
          ]}
        />
        <p role="status" className={`mt-5 min-h-[1.5em] font-[family-name:DM_Mono,ui-monospace,monospace] text-[12px] uppercase tracking-[0.04em] ${dark ? "text-[#b9b2a9]" : "text-[#6f6a64]"}`}>{note}</p>
      </div>
    </div>
  );
}
```

## Licencia

```
MIT License

Copyright (c) 2026 Hamza Al-Bulushi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
