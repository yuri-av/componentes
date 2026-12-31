// --- Component ---
"use client";

import * as React from "react";
import { Check, Copy, EyeOff, ChevronsRight, Gift } from "lucide-react";

export type PeelRewardProps = {
  amount?: string;
  label?: string;
  code?: string;
  brand?: string;
  onReveal?: () => void;
  onCopy?: (value: string) => void;
};

/** A presentation effect for a voucher already issued to the viewer. */
export function PeelReward({
  amount = "$50",
  label = "Store credit",
  brand = "Olea",
  code = "OLEA-F62K-9QJ",
  onReveal,
  onCopy,
}: PeelRewardProps = {}) {
  const [open, setOpen] = React.useState(false);
  const [move, slide] = React.useState(0);
  const [copied, setCopied] = React.useState(false);
  const [manual, selectCode] = React.useState(false);
  const start = React.useRef<number | null>(null);
  const dragged = React.useRef(false);
  const pos = React.useRef(0);
  const value = React.useRef<HTMLInputElement>(null);
  const foil = React.useRef<HTMLButtonElement>(null);
  const copyButton = React.useRef<HTMLButtonElement>(null);
  const uid = React.useId().replace(/:/g, "");
  const timer = React.useRef<ReturnType<typeof setTimeout>>();
  React.useEffect(() => () => clearTimeout(timer.current), []);
  function reveal() {
    setOpen(true);
    slide(0);
    pos.current = 0;
    requestAnimationFrame(() =>
      copyButton.current?.focus({ preventScroll: true }),
    );
    onReveal?.();
  }
  async function copy() {
    try {
      await navigator.clipboard.writeText(code);
    } catch {
      value.current?.select();
      selectCode(true);
      return;
    }
    selectCode(false);
    onCopy?.(code);
    setCopied(true);
    clearTimeout(timer.current);
    timer.current = setTimeout(() => setCopied(false), 1900);
  }
  function end(cancel = false) {
    if (start.current === null) return;
    start.current = null;
    if (!cancel && pos.current > 0.44) reveal();
    else {
      pos.current = 0;
      slide(0);
    }
  }
  return (
    <div className="pr-gift">
      <style>{rewardCSS}</style>
      <svg className="pr-art" aria-hidden="true" viewBox="-110 -110 220 220">
        <defs>
          <linearGradient id={uid + "a"} x1="0%" x2="84%" y1="25%" y2="80%">
            {[
              "#7fccaa",
              "#f9f0cb",
              "#69b6a7",
              "#fff9c7",
              "#c0ead7",
              "#88c69f",
            ].map((color, i) => (
              <stop key={color} offset={i / 5} stopColor={color} />
            ))}
          </linearGradient>
        </defs>
        <g fill="none" stroke={"url(#" + uid + "a)"}>
          {Array.from({ length: 60 }, (_, i) => (
            <ellipse
              key={i}
              cx="44"
              cy="0"
              rx="58"
              ry="27"
              transform={"rotate(" + i * 6 + ")"}
              strokeWidth=".75"
            />
          ))}
          {Array.from({ length: 9 }, (_, i) => (
            <circle key={i} r={32 + i * 1.65} strokeWidth=".47" />
          ))}
        </g>
        <path
          fill={"url(#" + uid + "a)"}
          d="M0 -28Q0 0 28 0Q0 0 0 28Q0 0 -28 0Q0 0 0 -28"
        />
      </svg>
      <div className="pr-brand">
        {brand}
        <span>®</span>
      </div>
      <div className="pr-amount">{amount}</div>
      <div className="pr-label">{label}</div>
      <div className="pr-base">
        <div className="pr-code">
          <input
            ref={value}
            readOnly
            aria-label="Voucher code"
            tabIndex={open ? 0 : -1}
            aria-hidden={!open}
            onFocus={(e) => e.target.select()}
            value={open || move ? code : ""}
          />
          {open && (
            <>
              <button
                type="button"
                ref={copyButton}
                title={manual ? "Use your keyboard to copy" : "Copy code"}
                aria-label={
                  copied ? "Copied" : manual ? "Code selected" : "Copy code"
                }
                onClick={copy}
              >
                {copied ? <Check size={16} /> : <Copy size={15} />}
              </button>
              <button
                type="button"
                aria-label="Cover code"
                title="Cover code"
                onClick={() => {
                  setOpen(false);
                  setCopied(false);
                  selectCode(false);
                  requestAnimationFrame(() =>
                    foil.current?.focus({ preventScroll: true }),
                  );
                }}
              >
                <EyeOff size={15} />
              </button>
            </>
          )}
        </div>
        <button
          ref={foil}
          className="pr-foil"
          type="button"
          aria-label="Reveal code"
          tabIndex={open ? -1 : 0}
          aria-hidden={open}
          style={{
            transform: "translateX(" + (open ? 105 : move * 100) + "%)",
            transition: move ? "none" : undefined,
          }}
          onPointerDown={(e) => {
            if (!e.isPrimary || e.button !== 0) return;
            dragged.current = false;
            start.current = e.clientX;
            e.currentTarget.setPointerCapture(e.pointerId);
          }}
          onPointerMove={(e) => {
            if (start.current === null || !e.isPrimary) return;
            const dx = e.clientX - start.current;
            if (Math.abs(dx) > 5) dragged.current = true;
            pos.current = Math.max(
              0,
              Math.min(1, dx / e.currentTarget.offsetWidth),
            );
            slide(pos.current);
          }}
          onPointerUp={(e) => {
            if (e.isPrimary) end();
          }}
          onLostPointerCapture={() => end(true)}
          onPointerCancel={() => end(true)}
          onClick={(e) => {
            if (!open && (!dragged.current || !e.detail)) reveal();
          }}
        >
          <ChevronsRight size={17} />
          <span>Reveal code</span>
          <Gift size={15} />
        </button>
      </div>
      <span role="status" className="pr-feedback">
        {manual ? "Select and copy the code" : copied ? "Copied" : ""}
      </span>
    </div>
  );
}
export default PeelReward;

const rewardCSS = `
.pr-gift{position:relative;isolation:isolate;width:min(100%,338px);text-align:left;border-radius:22px;overflow:hidden;padding:21px 22px;color:#fffdee;background:linear-gradient(115deg,#09473b,#12604f 65%,#0d4138);box-shadow:inset 0 0 0 1px #143b2338,inset 0 1px 1px #fff4,0 2px 3px #162f2c29,0 12px 22px -8px #062b2050,0 26px 40px -16px #0b372229;font:500 14px/1.2 Inter,system-ui,sans-serif;letter-spacing:-.02em}
.pr-gift,.pr-gift *{box-sizing:border-box}
.pr-gift:after{content:"";position:absolute;inset:0;pointer-events:none;z-index:-1;opacity:.31;background:repeating-radial-gradient(ellipse farthest-corner at 89% 24%,#aed4a1 0 .45px,transparent .65px 3.4px);mask-image:linear-gradient(110deg,#0002,#000)}
.pr-gift .pr-art{position:absolute;z-index:-1;width:68%;right:-14%;top:-16%;transform:rotate(8deg);filter:drop-shadow(0 1px 1px #19371e);transition:transform 1s cubic-bezier(.21,.69,.26,1)}
.pr-gift:hover .pr-art{transform:rotate(21deg)}
.pr-gift .pr-brand{font:normal 26px/1 Georgia,serif;letter-spacing:-.065em;margin-bottom:18px}
.pr-gift .pr-brand span{font:11px system-ui;vertical-align:top;margin-left:2px}
.pr-gift .pr-amount{font-size:48px;font-weight:490;letter-spacing:-.075em;line-height:1.06}
.pr-gift .pr-label{opacity:.84;font-size:13px;font-weight:430;margin-top:4px}
.pr-gift .pr-base{position:relative;margin-top:20px;height:43px;border-radius:11px;background:#0329207a;overflow:hidden;box-shadow:0 1px 0 #fbffef35,inset 0 1px 4px #03171666}
.pr-gift .pr-code,.pr-gift .pr-foil{position:absolute;inset:0;display:flex;align-items:center;padding:0 5px 0 13px}
.pr-gift .pr-code input{min-width:0;flex:1;color:inherit;background:none;font:500 clamp(13px,4.6vw,15px)/1 ui-monospace,monospace;border:none;letter-spacing:.01em;padding:0}
.pr-gift button{appearance:none;background:none;cursor:pointer;display:grid;place-items:center;padding:0;color:inherit;border:none;font:inherit;letter-spacing:inherit}
.pr-gift .pr-code button{width:32px;height:32px;border-radius:8px}
.pr-gift .pr-code button:hover{background:#ffffff21}
.pr-gift button:focus-visible,.pr-gift input:focus-visible{outline:2px solid #deffa9;outline-offset:-2px}
.pr-gift .pr-foil{display:flex;cursor:ew-resize;touch-action:pan-y;user-select:none;width:100%;padding:0 13px;justify-content:space-between;transition:transform .55s cubic-bezier(.14,.82,.22,1),background-position 1s;color:#25453d;border-radius:inherit;border:1px solid #ffffffbf;font-size:13px;font-weight:600;background:repeating-linear-gradient(70deg,#fff2 0px,transparent 1px 2px),linear-gradient(110deg,#85c9ae,#f8efd6,#ccebe2,#bfdcd7,#f6ead7,#d4f4eb,#bee1d7,#fff4d4);background-size:auto,185% 100%;box-shadow:-3px 0 6px #0002,inset 5px 0 3px -3px #fffc}
.pr-gift .pr-foil:hover{background-position:0 0,100% 50%}
.pr-gift .pr-foil:focus-visible{outline-color:#121e1c}
.pr-gift .pr-feedback{position:absolute;right:22px;bottom:71px;font-size:11px;text-shadow:0 1px 6px black}
@media(prefers-reduced-motion:reduce){.pr-gift *{transition:none!important}}
`;


// --- Demo ---
import * as React from "react";
import { PeelReward } from "@/components/ui/peel-to-reveal-gift-code";

export default function Demo() {
  return (
    <div style={{ display: "flex", minHeight: "100vh", width: "100%", alignItems: "center", justifyContent: "center", padding: "20px", boxSizing: "border-box", backgroundColor: "#e7efeb" }}>
      <PeelReward />
    </div>
  );
}
