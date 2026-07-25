# Butler AI → NEXUS Visual Re-Skin · Complete Handoff

**Read this whole file before changing anything.** It contains the target design system, an audit of the current codebase, the exact order of operations, and the traps that will break the app if you hit them.

---

## 0. TL;DR for the next AI

You are re-skinning **Butler AI** (Expo / React Native, `app/` + `components/` + `constants/`) so it visually matches **NEXUS Command Center** (a React web app, snapshot in Appendix A).

Direction of the port: **NEXUS is the reference. Butler is what changes.** Do not modify NEXUS.

Four steps, in this order:

| # | Action | Cost | Effect |
|---|---|---|---|
| 1 | Add `constants/nexusTheme.ts` | free, new file | Establishes the single source of truth |
| 2 | Replace `constants/tokens.ts` | free, drop-in | Re-skins the 14 files importing it |
| 3 | Run `node scripts/reskin-colors.mjs` | free, offline | Rewrites ~1,510 hardcoded colours across 137 files |
| 4 | Swap in `components/nexus/*` | free, new files | Header, ticker, stat cards, chat, tab bar, panels |

Steps 1–3 cost nothing and do most of the work. Do them first, look at the result, then decide how much of step 4 you need.

---

## 1. What the two apps are

**NEXUS Command Center** — React + Tailwind + shadcn/ui. All colour lives in HSL CSS custom properties on `:root`. Fonts: Sora (display/body) + IBM Plex Mono (data). Its look: navy-tinted near-black, electric blue accent, violet as the gradient partner, generous 12px radii, hairline borders, mono uppercase labels with very wide tracking, sparkline stat cards.

**Butler AI** — Expo Router app, Android/iOS. Screens in `app/(tabs)/`, ~120 components in `components/ui/`, tokens in `constants/`. Its look before this work: cyan/green cyberpunk with heavy glows and tiny 7.5–10px mono type.

---

## 2. The target design system

Exact hex conversions of NEXUS's CSS variables. These are the numbers to use — do not eyeball them.

### Backgrounds — navy-tinted, never neutral black

| Token | Hex | CSS var | Use |
|---|---|---|---|
| `bg` | `#080B11` | `--background` | Root screen |
| `surface1` | `#0F121A` | `--surface-1` | Cards, popovers, header |
| `surface2` | `#151923` | `--surface-2` | Ticker bar, inputs |
| `surface3` | `#1A1F2E` | `--surface-3` | Muted fills, pressed |
| `surface4` | `#21273B` | `--surface-4` | Elevated |

### Text

| Token | Hex | Use |
|---|---|---|
| `text` | `#DEE2ED` | Headings, primary copy |
| `textMid` | `#8792AB` | Secondary |
| `textDim` | `#4F5972` | Labels, captions, deltas |
| `textFaint` | `#2C3244` | Grid lines, disabled |

### Borders — hairlines, not glows

| Token | Hex | Use |
|---|---|---|
| `border` | `#1D2334` | Default 1px card border |
| `border2` | `#252C41` | Inputs, dividers |
| `borderGlow` | `#2D3858` | Hover / focus |
| `borderActive` | `#39507F` | Selected |

### Brand + signals

| Token | Hex | Role |
|---|---|---|
| `primary` | `#3C83F6` | **The accent.** Buttons, active states, links, most sparklines |
| `primaryGlow` | `#61A6FA` | Bright variant, ice-blue highlights |
| `purple` | `#A855F7` | Gradient partner + AI/knowledge features |
| `green` | `#10B77A` | Success, online, uptime |
| `red` | `#EF4343` | Errors, offline, threats |
| `amber` | `#F59F0A` | Warnings, RAM |
| `cyan` | `#07B6D5` | Latency, network |
| `teal` | `#14B8A5` | Files, storage |
| `orange` | `#F3671B` | Logs |
| `pink` | `#EC4699` | Cosmetics |
| `lime` | `#82CB15` | Rarely used |
| `net` | `#00E6A1` | Connected / healthy |

### Gradients

```ts
brand:  ['#3C83F6', '#A855F7']   // 135° — logo tile, primary CTA, send button
signal: ['#10B77A', '#14B8A5']   // 135° — healthy states
```

The brand gradient appears in **exactly two or three places per screen**. It is not a background treatment.

### Geometry

```
radius:  sm 8 · md 10 · lg 12 (cards) · xl 16 · pill 999
spacing: xs 4 · sm 8 · md 12 · lg 16 · xl 24 · xxl 32
border:  always 1px hairline
shadow:  card 0/2/12 black@40% · glowBrand 0/0/24 blue@35% (logo + CTA only)
```

### Type

NEXUS uses Sora + IBM Plex Mono. Butler already loads Inter + Share Tech Mono + Orbitron, so:

| Role | Butler font | Where |
|---|---|---|
| Display / values | `Inter_700Bold` | Stat values, hero headline, wordmark |
| Body | `Inter_400Regular` | Prose, chat messages, descriptions |
| Data / labels | `ShareTechMono_400Regular` | Labels, ticker, timestamps, pills, tabs |

**Tracking is not optional.** `SYSTEM VITALS` reads correctly only at `letterSpacing: 3`. The eyebrow under the wordmark needs `3.2`. Stat labels need `2.4`. Drop these and the HUD character disappears entirely.

**Minimum sizes.** The old Butler scale bottomed out at 7.5px, which is unreadable on a phone. Floors now: labels 11, body 14, data 13, stat values 30.

---

## 3. Audit of the current Butler codebase

Run before starting. These are measured numbers, not estimates.

### Four competing colour systems

| File | Importers | State |
|---|---|---|
| `constants/tokens.ts` | 14 | Cyan/green cyberpunk. **Replaced in step 2.** |
| `constants/designSystem.ts` | 5 | `NCX` palette — cyan `#00d4ff` on `#0a0b0f`. Fixed by codemod. |
| `constants/theme.ts` | 5 | Orange `#FF6A1F` primary. Fixed by codemod. |
| `constants/designTokens.ts` | 0 | **Dead file.** Its comments say "electric blue" but every value is orange `#FF6A1F` — a find-and-replace went wrong at some point. Nothing imports it. Safe to delete. |
| `constants/typography.ts` | 26 | Font families only, no colour. **Leave alone.** |

### Hardcoded colour

```
1,590 hex literals across 116 files in app/ + components/
```

That is the real obstacle, and it is why editing token files alone will not re-skin the app. The codemod in step 3 handles it.

Most-used legacy values and where they go:

| Legacy | Count | → NEXUS | Why |
|---|---|---|---|
| `#00FF88` | 183 | `#10B77A` | Old success green |
| `#00E5FF` | 101 | `#3C83F6` | **Butler's old primary → NEXUS blue.** Single highest-impact swap |
| `#FFB020` | 64 | `#F59F0A` | Amber |
| `#CC44FF` | 51 | `#A855F7` | Violet |
| `#FF3344` | 38 | `#EF4343` | Red |
| `#6EE7FF` | 25 | `#61A6FA` | Butler's ice-blue signature |
| `#FF6A1F` | 25 | `#3C83F6` | The stray orange "primary" |

Mapping Butler's cyan to NEXUS blue is the change that matters most. Map it to NEXUS's `cyan` instead and you get a recoloured cyberpunk app rather than something that reads as NEXUS.

---

## 4. Step-by-step

### Step 1 — Add the theme

Copy `constants/nexusTheme.ts` into the project. It exports `NEXUS`, `GRADIENT`, `FONT`, `TYPE`, `RADIUS`, `SPACE`, `SHADOW`, `alpha()`, `chip()`, `CARD`. Nothing imports it yet, so this cannot break anything.

### Step 2 — Replace `constants/tokens.ts`

Drop-in replacement. **Every export name, key and function signature is unchanged** — `COLOR`, `FONT`, `SPACE`, `RADIUS`, `TYPE`, `SHADOW`, `glow()`, `hex()`, `stripe5()`. Only values moved. The 14 importing files compile untouched.

One deliberate remap to know about: `COLOR.cyan` now returns `#3C83F6` (blue). Every existing `COLOR.cyan` call site becomes the brand accent, which is what you want.

### Step 3 — Run the codemod

```bash
node scripts/reskin-colors.mjs --dry     # report only
node scripts/reskin-colors.mjs           # apply
node scripts/reskin-colors.mjs --revert  # undo from .reskin-backup
```

Commit before applying so you can diff. Expected output:

```
Files scanned:  276
Files changed:  137
Values changed: 1510
```

The script prints every colour it could not map. Add the ones that matter to `MAP` at the top of the file and re-run. `#FFFFFF` is deliberately excluded — mapping white would turn every white label into a dark rectangle.

### Step 4 — Swap in components

Copy `components/nexus/` into the project.

```
NexusStickyHeader   gradient logo tile, wordmark, eyebrow, status pill, icon buttons
NexusTicker         CPU ▼62% RAM ▲48% … seamless marquee
NexusSectionHeader  "SYSTEM VITALS ──── [LIVE]"
NexusStatCard       label / huge coloured value / delta / SVG sparkline
NexusCornerPanel    rounded card with four corner brackets — the hero container
NexusUptimeBars     30-day health strip
NexusPill           ● ONLINE / ⬡ SECURE chips
NexusChat           Butler console
NexusTabBar         bottom navigation
```

Example screen:

```tsx
import {
  NexusStickyHeader, NexusTicker, NexusSectionHeader, NexusStatCard,
  NexusCornerPanel, NexusUptimeBars, NexusPill, NexusChat,
} from '@/components/nexus';
import { NEXUS, TYPE, SPACE } from '@/constants/nexusTheme';

export default function NexusHome() {
  return (
    <View style={{ flex: 1, backgroundColor: NEXUS.bg }}>
      <NexusStickyHeader wordmark="NEXUS" eyebrow="COMMAND · V1.0.43782" status="online" />
      <NexusTicker items={[
        { label: 'CPU',   value: '62%',  dir: 'down' },
        { label: 'RAM',   value: '48%',  dir: 'up'   },
        { label: 'REQ/S', value: '4.2k', dir: 'up'   },
      ]} />

      <ScrollView contentContainerStyle={{ padding: SPACE.lg, gap: SPACE.xl }}>
        <NexusCornerPanel accent={NEXUS.primary}>
          <View style={{ flexDirection: 'row', gap: SPACE.sm, marginBottom: SPACE.md }}>
            <NexusPill label="Online" tone="green" dot />
            <NexusPill label="Secure" tone="blue" />
          </View>
          <Text style={TYPE.hero}>All Systems Operational</Text>
          <Text style={TYPE.body}>10 services · 12 nodes · 4 regions · 0 incidents</Text>
          <NexusUptimeBars days={['ok','ok','warn','ok','ok','none','ok']} />
        </NexusCornerPanel>

        <View>
          <NexusSectionHeader title="System Vitals" badge="Live" badgeTone="green" />
          <View style={{ flexDirection: 'row', flexWrap: 'wrap', gap: SPACE.md }}>
            <NexusStatCard label="Uptime"   value="99.98%" delta="+0.02%" tone="green" data={[4,7,5,8,6,9,7,8]} />
            <NexusStatCard label="Requests" value="48.2k"  delta="+12%"   tone="blue"  data={[3,6,4,7,5,8,6,9]} />
            <NexusStatCard label="Latency"  value="142ms"  delta="-8ms"   tone="cyan"  data={[8,5,7,4,6,3,5,4]} />
            <NexusStatCard label="Errors"   value="0.04%"  delta="-0.01%" tone="red"   data={[5,8,4,7,3,6,4,5]} />
          </View>
        </View>

        <NexusChat title="Butler · AI" onSend={handleSend} messages={messages} />
      </ScrollView>
    </View>
  );
}
```

---

## 5. Traps — read before editing these files

### `app/(tabs)/_layout.tsx` has a black-screen contract

The file opens with an explicit contract. The critical clause:

> `<Tabs>` is ALWAYS the DIRECT root element returned from this component. Never wrap it in View/Animated.View — breaks Expo Router's ContextNavigator WeakMap and causes "Invalid value used as weak map key" on every platform.

If you want `NexusTabBar`, pass it through the `tabBar` prop. **Do not wrap `<Tabs>`.**

```tsx
<Tabs
  tabBar={(props) => <NexusTabBar {...props} />}
  screenOptions={{ headerShown: false }}
/>
```

The same file also runs three watchdog timers guarding against AsyncStorage hangs. Leave that logic alone — it is not styling.

### `constants/typography.ts` is imported by 26 files

It defines font families only. Changing colour there is not necessary and the blast radius is large.

### `#FFFFFF` must stay white

The codemod excludes it. If you add your own replacements, keep that exclusion.

### Don't add glows back

Butler's old look leaned on wide coloured shadows everywhere. NEXUS uses shadow for depth (black, subtle) and reserves coloured glow for the logo tile and the primary CTA. Two per screen, maximum.

---

## 6. Screen-by-screen checklist

| Screen | Priority | Notes |
|---|---|---|
| `app/(tabs)/nexushome.tsx` | 1 | The hero screen. Header + ticker + corner panel + stat grid |
| `app/(tabs)/butler.tsx` | 2 | Swap the chat UI for `NexusChat` |
| `app/(tabs)/index.tsx` | 3 | Landing — header + section headers |
| `app/(tabs)/scripts.tsx` | 4 | List rows: `surface1` fill, `border` hairline, one accent per row |
| `app/(tabs)/logs.tsx` | 5 | Mono throughout; severity uses red/amber/green |
| `app/(tabs)/connect.tsx` | 5 | Status pills + corner panel |
| `app/(tabs)/settings.tsx` | 6 | Rows on `surface1`, dividers `border` |
| `app/(tabs)/knowledge.tsx` | 6 | Purple accent (AI/KB feature) |
| Remaining tabs | 7 | Mostly handled by the codemod |

---

## 7. Definition of done

- [ ] `--dry` report shows no unmapped colours above ~5 occurrences
- [ ] No screen uses a background other than `bg` / `surface1` / `surface2`
- [ ] Every border is 1px and one of the four border tokens
- [ ] Brand gradient appears at most 3× per screen
- [ ] No text below 11px anywhere
- [ ] All labels/data mono + uppercase + tracked; all prose Inter
- [ ] Coloured glow only on the logo tile and primary CTA
- [ ] Tab bar passed via `tabBar` prop, `<Tabs>` still the direct root
- [ ] App boots on Android without a black screen (the three watchdogs still fire)
- [ ] Side-by-side against Appendix A: same weight, same rhythm, same restraint

---

## 8. Design rules, stated plainly

Things that make it look like NEXUS:

1. Navy-tinted darks. `#080B11`, never `#000000`.
2. Blue is the accent; violet is the gradient partner, not a second primary.
3. Hairline borders. 1px, dark navy, no glow.
4. Wide tracking on every mono label.
5. One accent colour per card, and the sparkline matches the value.
6. Generous radii — 12px cards, 8px controls, pill chips.
7. Mono for data, Inter for prose. Never mono paragraphs.
8. Colour appears at full strength only in stat values, pills and icons. Everything else is grey.

Things that will break the resemblance:

- Full-perimeter glowing borders
- Gradient backgrounds behind content
- Type under 11px
- Two accent colours in one card
- Pure black or pure grey surfaces
- Mono body copy

---

## Appendix A — NEXUS reference

The complete snapshot is shipped alongside this file at `reference/NEXUS_REFERENCE.html` — open it in a browser to see the target live.

What follows is that same file, inlined here so this document is self-contained. The ~106KB Tailwind reset preamble is omitted because it carries no design information; everything below is the design-bearing part: the complete token block, the custom component classes, and the full rendered markup.


### A.1 — Design tokens (verbatim `:root`)

```css
:root {
  --background: 222 35% 5%;
  --foreground: 222 30% 90%;
  --surface-1: 222 28% 8%;
  --surface-2: 222 26% 11%;
  --surface-3: 224 28% 14%;
  --surface-4: 225 28% 18%;
  --card: 222 28% 8%;
  --card-foreground: 222 30% 90%;
  --popover: 222 28% 8%;
  --popover-foreground: 222 30% 90%;
  --text-mid: 222 18% 60%;
  --text-dim: 224 18% 38%;
  --text-faint: 224 22% 22%;
  --border: 224 28% 16%;
  --border-2: 225 28% 20%;
  --border-glow: 224 32% 26%;
  --border-active: 220 38% 36%;
  --input: 225 28% 18%;
  --ring: 217 91% 60%;
  --primary: 217 91% 60%;
  --primary-foreground: 222 47% 8%;
  --primary-glow: 213 94% 68%;
  --secondary: 224 28% 14%;
  --secondary-foreground: 222 30% 90%;
  --muted: 224 28% 14%;
  --muted-foreground: 222 18% 60%;
  --accent: 217 91% 60%;
  --accent-foreground: 222 47% 8%;
  --destructive: 0 84% 60%;
  --destructive-foreground: 0 0% 100%;
  --signal-green: 158 84% 39%;
  --signal-red: 0 84% 60%;
  --signal-amber: 38 92% 50%;
  --signal-purple: 271 91% 65%;
  --signal-cyan: 189 94% 43%;
  --signal-pink: 330 81% 60%;
  --signal-teal: 173 80% 40%;
  --signal-orange: 21 90% 53%;
  --signal-lime: 84 81% 44%;
  --signal-net: 162 100% 45%;
  --gradient-brand: linear-gradient(135deg, hsl(217 91% 60%), hsl(271 91% 65%));
  --gradient-signal: linear-gradient(135deg, hsl(158 84% 39%), hsl(173 80% 40%));
  --gradient-mesh: radial-gradient(ellipse 70% 60% at 15% -5%, hsl(217 91% 60% / .06), transparent 65%), radial-gradient(ellipse 50% 40% at 85% 5%, hsl(271 91% 65% / .04), transparent 55%), radial-gradient(ellipse 60% 50% at 50% 105%, hsl(162 100% 45% / .03), transparent 60%);
  --glow-brand: 0 0 24px hsl(217 91% 60% / .35);
  --glow-net: 0 0 16px hsl(162 100% 45% / .4);
  --shadow-card: 0 2px 12px hsl(0 0% 0% / .4);
  --shadow-lg: 0 8px 40px hsl(0 0% 0% / .5);
  --shadow-xl: 0 20px 60px hsl(0 0% 0% / .6);
  --radius: .75rem;
  --radius-sm: .5rem;
  --transition-base: cubic-bezier(.4, 0, .2, 1);
  --sidebar-background: 222 28% 8%;
  --sidebar-foreground: 222 30% 90%;
  --sidebar-primary: 217 91% 60%;
  --sidebar-primary-foreground: 222 47% 8%;
  --sidebar-accent: 224 28% 14%;
  --sidebar-accent-foreground: 222 30% 90%;
  --sidebar-border: 224 28% 16%;
  --sidebar-ring: 217 91% 60%;
 
}
```

### A.2 — Custom component classes and keyframes

```css
.grid-overlay { background-image: linear-gradient(hsl(var(--text-faint)) 1px,transparent 1px),linear-gradient(90deg,hsl(var(--text-faint)) 1px,transparent 1px); background-size: 50px 50px; opacity: 0.025; }

.gradient-text { background-image: ; background-position-x: ; background-position-y: ; background-size: ; background-repeat: ; background-attachment: ; background-origin: ; background-color: ; -webkit-text-fill-color: transparent; background-clip: text; }

.pill-mono { display: inline-flex; align-items: center; gap: 0.375rem; border-radius: 9999px; padding: 0.25rem 0.625rem; font-family: "IBM Plex Mono", monospace; font-size: 10px; font-weight: 600; letter-spacing: 0.05em; }

.signal-dot { height: 0.375rem; width: 0.375rem; border-radius: 9999px; background-color: currentcolor; animation: 2s ease 0s infinite normal none running blink; }

.panel { border-radius: 0.75rem; border-width: 1px; border-color: hsl(var(--border)); background-color: hsl(var(--surface-1)); transition-property: all; transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1); transition-duration: 0.15s; box-shadow: var(--shadow-card); }

.panel:hover { border-color: hsl(var(--border-glow)); }

.panel-pad { padding: 1rem; }

.scanlines { background: repeating-linear-gradient(0deg,transparent,transparent 3px,hsl(var(--background) / .3) 3px,hsl(var(--background) / .3) 4px); }

.bg-gradient-brand { background-image: var(--gradient-brand); }

.bg-gradient-brand { background: var(--gradient-brand); }

.shadow-glow-brand { --tw-shadow: var(--glow-brand); --tw-shadow-colored: var(--glow-brand); box-shadow: var(--tw-ring-offset-shadow, 0 0 #0000),var(--tw-ring-shadow, 0 0 #0000),var(--tw-shadow); }

.shadow-glow-brand { box-shadow: var(--glow-brand); }

@keyframes fade-in { 
  0% { opacity: 0; transform: translateY(8px); }
  100% { opacity: 1; transform: translateY(0px); }
}

@keyframes ping { 
  75%, 100% { transform: scale(2); opacity: 0; }
}

@keyframes pulse { 
  50% { opacity: 0.5; }
}

@keyframes enter { 
  0% { opacity: var(--tw-enter-opacity, 1); transform: translate3d(var(--tw-enter-translate-x, 0),var(--tw-enter-translate-y, 0),0) scale3d(var(--tw-enter-scale, 1),var(--tw-enter-scale, 1),var(--tw-enter-scale, 1)) rotate(var(--tw-enter-rotate, 0)); }
}

@keyframes exit { 
  100% { opacity: var(--tw-exit-opacity, 1); transform: translate3d(var(--tw-exit-translate-x, 0),var(--tw-exit-translate-y, 0),0) scale3d(var(--tw-exit-scale, 1),var(--tw-exit-scale, 1),var(--tw-exit-scale, 1)) rotate(var(--tw-exit-rotate, 0)); }
}

@keyframes blink { 
  0%, 100% { opacity: 1; }
  50% { opacity: 0.3; }
}

@keyframes pulse-glow { 
  0%, 100% { box-shadow: 0 0 24px hsl(var(--primary) / .3); }
  50% { box-shadow: 0 0 48px hsl(var(--primary) / .5); }
}

@keyframes shimmer { 
  0% { transform: translate(-100%); }
  100% { transform: translate(100%); }
}

@keyframes tab-fade { 
  0% { opacity: 0; transform: translateY(6px); }
  100% { opacity: 1; transform: none; }
}

@keyframes scroll-x { 
  0% { transform: translate(0px); }
  100% { transform: translate(-50%); }
}

@keyframes spin { 
  100% { transform: rotate(360deg); }
}

@keyframes fade-in { 
  0% { opacity: 0; transform: translateY(4px); }
  100% { opacity: 1; transform: none; }
}

@keyframes accordion-up { 
  0% { height: var(--radix-accordion-content-height); }
  100% { height: 0px; }
}

@keyframes accordion-down { 
  0% { height: 0px; }
  100% { height: var(--radix-accordion-content-height); }
}

@keyframes swipe-out-left { 
  0% { transform: var(--y) translate(var(--swipe-amount-x)); opacity: 1; }
  100% { transform: var(--y) translate(calc(var(--swipe-amount-x) - 100%)); opacity: 0; }
}

@keyframes swipe-out-right { 
  0% { transform: var(--y) translate(var(--swipe-amount-x)); opacity: 1; }
  100% { transform: var(--y) translate(calc(var(--swipe-amount-x) + 100%)); opacity: 0; }
}

@keyframes swipe-out-up { 
  0% { transform: var(--y) translateY(var(--swipe-amount-y)); opacity: 1; }
  100% { transform: var(--y) translateY(calc(var(--swipe-amount-y) - 100%)); opacity: 0; }
}

@keyframes swipe-out-down { 
  0% { transform: var(--y) translateY(var(--swipe-amount-y)); opacity: 1; }
  100% { transform: var(--y) translateY(calc(var(--swipe-amount-y) + 100%)); opacity: 0; }
}

@keyframes sonner-fade-in { 
  0% { opacity: 0; transform: scale(0.8); }
  100% { opacity: 1; transform: scale(1); }
}

@keyframes sonner-fade-out { 
  0% { opacity: 1; transform: scale(1); }
  100% { opacity: 0; transform: scale(0.8); }
}

@keyframes sonner-spin { 
  0% { opacity: 1; }
  100% { opacity: 0.15; }
}
```

### A.3 — Rendered markup

Full body of the snapshot. Read it for structure and class usage — the header, ticker, hero panel, stat grid and section headers are all here.

```html
<div id="root"><div role="region" aria-label="Notifications (F8)" tabindex="-1" style=""><span aria-hidden="true" tabindex="0" style="position: fixed; border: 0px; width: 1px; height: 1px; padding: 0px; margin: -1px; overflow: hidden; clip: rect(0px, 0px, 0px, 0px); white-space: nowrap; overflow-wrap: normal;"></span><ol tabindex="-1" class="fixed top-0 z-[100] flex max-h-screen w-full flex-col-reverse p-4 sm:bottom-0 sm:right-0 sm:top-auto sm:flex-col md:max-w-[420px]"><li role="status" aria-live="off" aria-atomic="true" tabindex="0" data-state="open" data-swipe-direction="right" class="group pointer-events-auto relative flex w-full items-center justify-between space-x-4 overflow-hidden rounded-md p-6 pr-8 shadow-lg transition-all data-[swipe=cancel]:translate-x-0 data-[swipe=end]:translate-x-[var(--radix-toast-swipe-end-x)] data-[swipe=move]:translate-x-[var(--radix-toast-swipe-move-x)] data-[swipe=move]:transition-none data-[state=open]:animate-in data-[state=closed]:animate-out data-[swipe=end]:animate-out data-[state=closed]:fade-out-80 data-[state=closed]:slide-out-to-right-full data-[state=open]:slide-in-from-top-full data-[state=open]:sm:slide-in-from-bottom-full border bg-background text-foreground" data-radix-collection-item="" style="user-select: none; touch-action: none;"><div class="grid gap-1"><div class="text-sm font-semibold">Bundle downloaded</div><div class="text-sm opacity-90">nexus-1.0.43782-full-bundle.zip · 78 source files</div></div><button type="button" class="absolute right-2 top-2 rounded-md p-1 text-foreground/50 opacity-0 transition-opacity group-hover:opacity-100 group-[.destructive]:text-red-300 hover:text-foreground group-[.destructive]:hover:text-red-50 focus:opacity-100 focus:outline-none focus:ring-2 group-[.destructive]:focus:ring-red-400 group-[.destructive]:focus:ring-offset-red-600" toast-close="" data-radix-toast-announce-exclude=""><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-x h-4 w-4"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg></button></li></ol><span aria-hidden="true" tabindex="0" style="position: fixed; border: 0px; width: 1px; height: 1px; padding: 0px; margin: -1px; overflow: hidden; clip: rect(0px, 0px, 0px, 0px); white-space: nowrap; overflow-wrap: normal;"></span></div><section aria-label="Notifications alt+T" tabindex="-1" aria-live="polite" aria-relevant="additions text" aria-atomic="false"></section><div class="min-h-screen relative"><div class="grid-overlay fixed inset-0 -z-10 pointer-events-none"></div><div class="fixed inset-0 -z-10 pointer-events-none bg-[radial-gradient(ellipse_60%_40%_at_50%_-10%,hsl(var(--primary)/0.08),transparent_70%)]"></div><header class="sticky top-0 z-40 backdrop-blur-xl bg-background/80 border-b border-border"><div class="max-w-[1600px] mx-auto px-4 py-3 flex items-center justify-between gap-3 flex-wrap"><div class="flex items-center gap-3"><div class="w-10 h-10 rounded-xl bg-gradient-brand flex items-center justify-center shadow-glow-brand"><svg viewBox="0 0 32 32" class="w-5 h-5"><defs><linearGradient id="hexg" x1="0" y1="0" x2="1" y2="1"><stop offset="0%" stop-color="#fff" stop-opacity="0.95"></stop><stop offset="100%" stop-color="#fff" stop-opacity="0.7"></stop></linearGradient></defs><polygon points="16,2 28,9 28,23 16,30 4,23 4,9" fill="none" stroke="url(#hexg)" stroke-width="2"></polygon><circle cx="16" cy="16" r="4" fill="url(#hexg)"></circle><line x1="16" y1="6" x2="16" y2="12" stroke="url(#hexg)" stroke-width="1.5"></line><line x1="16" y1="20" x2="16" y2="26" stroke="url(#hexg)" stroke-width="1.5"></line><line x1="7" y1="11" x2="12" y2="14" stroke="url(#hexg)" stroke-width="1.5"></line><line x1="20" y1="18" x2="25" y2="21" stroke="url(#hexg)" stroke-width="1.5"></line></svg></div><div><div class="text-lg font-black tracking-[0.15em] gradient-text leading-none">NEXUS</div><div class="text-[9px] text-dim font-mono tracking-[0.3em] uppercase mt-0.5">Command · v1.0.43782</div></div></div><div class="flex items-center gap-2 flex-wrap"><div class="pill-mono bg-signal-green/10 border border-signal-green/20 text-signal-green"><span class="signal-dot"></span> ONLINE</div><div class="pill-mono bg-signal-net/10 border border-signal-net/20 text-signal-net hidden sm:inline-flex"><svg xmlns="http://www.w3.org/2000/svg" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-wifi"><path d="M12 20h.01"></path><path d="M2 8.82a15 15 0 0 1 20 0"></path><path d="M5 12.859a10 10 0 0 1 14 0"></path><path d="M8.5 16.429a5 5 0 0 1 7 0"></path></svg> 1.2 Gb/s</div><div class="pill-mono bg-primary/10 border border-primary/20 text-primary-glow hidden md:inline-flex font-mono">15:56:08</div><button class="w-9 h-9 rounded-lg bg-surface-2 border border-border hover:border-border-glow flex items-center justify-center transition-all"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell text-mid"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"></path><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"></path></svg></button><button class="w-9 h-9 rounded-lg bg-surface-2 border border-border hover:border-border-glow flex items-center justify-center transition-all"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-search text-mid"><circle cx="11" cy="11" r="8"></circle><path d="m21 21-4.3-4.3"></path></svg></button></div></div></header><div class="overflow-hidden border-y border-border bg-[hsl(var(--surface-2))]"><div class="flex gap-8 py-2 whitespace-nowrap" style="animation: 35s linear 0s infinite normal none running scroll-x;"><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">CPU</span><span style="color: hsl(var(--signal-red));">▼ 62%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">RAM</span><span style="color: hsl(var(--signal-green));">▲ 48%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">REQ/s</span><span style="color: hsl(var(--signal-green));">▲ 4.2k</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">AI tok/s</span><span style="color: hsl(var(--signal-green));">▲ 18.4k</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Crawled</span><span style="color: hsl(var(--signal-green));">▲ 2.4M</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Errors</span><span style="color: hsl(var(--signal-red));">▼ 0.04%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Edge p50</span><span style="color: hsl(var(--signal-red));">▼ 142ms</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Cache hit</span><span style="color: hsl(var(--signal-green));">▲ 94%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Active</span><span style="color: hsl(var(--signal-green));">▲ 1,284</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Cost/h</span><span style="color: hsl(var(--signal-red));">▼ $2.84</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">CPU</span><span style="color: hsl(var(--signal-red));">▼ 62%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">RAM</span><span style="color: hsl(var(--signal-green));">▲ 48%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">REQ/s</span><span style="color: hsl(var(--signal-green));">▲ 4.2k</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">AI tok/s</span><span style="color: hsl(var(--signal-green));">▲ 18.4k</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Crawled</span><span style="color: hsl(var(--signal-green));">▲ 2.4M</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Errors</span><span style="color: hsl(var(--signal-red));">▼ 0.04%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Edge p50</span><span style="color: hsl(var(--signal-red));">▼ 142ms</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Cache hit</span><span style="color: hsl(var(--signal-green));">▲ 94%</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Active</span><span style="color: hsl(var(--signal-green));">▲ 1,284</span></div><div class="flex items-center gap-2 font-mono text-[10.5px]"><span class="text-dim tracking-wider uppercase">Cost/h</span><span style="color: hsl(var(--signal-red));">▼ $2.84</span></div></div></div><main class="max-w-[1600px] mx-auto px-4 pt-6 pb-28 animate-fade-in"><div class="space-y-5 max-w-3xl"><div class="flex items-center gap-3 mb-3"><div class="sec-label whitespace-nowrap">Snapshot · Export</div><div class="flex-1 h-px bg-gradient-to-r from-border to-transparent"></div><div class="pill-mono bg-surface-2 border border-border text-dim">v1.0.43782</div></div><div class="panel panel-pad relative overflow-hidden"><div class="absolute -top-10 -right-10 w-40 h-40 rounded-full bg-gradient-brand opacity-20 blur-3xl"></div><div class="relative"><div class="flex items-center gap-3 mb-3"><div class="w-11 h-11 rounded-xl bg-gradient-brand flex items-center justify-center shadow-glow-brand"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-file-code text-white"><path d="M10 12.5 8 15l2 2.5"></path><path d="m14 12.5 2 2.5-2 2.5"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7z"></path></svg></div><div><div class="font-bold text-sm">Download Snapshot ZIP</div><div class="text-[11px] text-dim font-mono">index.html + assets · works offline</div></div></div><p class="text-xs text-mid leading-relaxed mb-4">Packages the live UI into a single <code class="font-mono text-primary-glow">.zip</code> with inlined CSS, fetched images, and a README. Version <span class="font-mono text-primary-glow">v1.0.43782</span> · uses Web Share on mobile so the file lands in Files / Downloads.</p><button class="w-full sm:w-auto px-6 py-3 rounded-full bg-gradient-brand text-white text-xs font-bold tracking-widest uppercase shadow-glow-brand hover:scale-[1.02] active:scale-95 transition-transform disabled:opacity-60"><svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-sparkles inline mr-2"><path d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"></path><path d="M20 3v4"></path><path d="M22 5h-4"></path><path d="M4 17v2"></path><path d="M5 18H3"></path></svg> Download nexus-1.0.43782.zip</button></div></div><div class="panel panel-pad relative overflow-hidden border-primary/40"><div class="absolute -top-10 -left-10 w-40 h-40 rounded-full bg-signal-green/20 blur-3xl"></div><div class="relative"><div class="flex items-center gap-3 mb-3"><div class="w-11 h-11 rounded-xl bg-signal-green/20 border border-signal-green/40 flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-download text-signal-green"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" x2="12" y1="15" y2="3"></line></svg></div><div><div class="font-bold text-sm">Auto Download HTML Source</div><div class="text-[11px] text-dim font-mono">single .html · one tap · mobile ready</div></div></div><p class="text-xs text-mid leading-relaxed mb-4">Instantly saves the entire app as one self-contained <code class="font-mono text-signal-green">.html</code> file with all CSS inlined. No share sheet, no zip — just a direct download that starts the moment you tap.</p><button class="w-full sm:w-auto px-6 py-3 rounded-full bg-signal-green text-background text-xs font-bold tracking-widest uppercase shadow-lg hover:scale-[1.02] active:scale-95 transition-transform disabled:opacity-60 inline-flex items-center justify-center gap-2"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-download"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" x2="12" y1="15" y2="3"></line></svg>Download nexus-1.0.43782.html</button></div></div><div class="panel panel-pad relative overflow-hidden border-signal-net/40"><div class="absolute -bottom-10 -right-10 w-40 h-40 rounded-full bg-signal-net/20 blur-3xl"></div><div class="relative"><div class="flex items-center gap-3 mb-3"><div class="w-11 h-11 rounded-xl bg-signal-net/20 border border-signal-net/40 flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-package text-signal-net"><path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"></path><path d="M12 22V12"></path><path d="m3.3 7 7.703 4.734a2 2 0 0 0 1.994 0L20.7 7"></path><path d="m7.5 4.27 9 5.15"></path></svg></div><div><div class="font-bold text-sm">Download Full Bundle</div><div class="text-[11px] text-dim font-mono">snapshot.html + /source · React + TS tree</div></div></div><p class="text-xs text-mid leading-relaxed mb-4">One <code class="font-mono text-signal-net">.zip</code> containing the rendered snapshot AND the complete React/TypeScript source code — every component, hook, style, config and edge function. Run<code class="font-mono text-signal-net"> npm install &amp;&amp; npm run dev</code> to rebuild locally.</p><button class="w-full sm:w-auto px-6 py-3 rounded-full bg-signal-net text-background text-xs font-bold tracking-widest uppercase shadow-lg hover:scale-[1.02] active:scale-95 transition-transform disabled:opacity-60 inline-flex items-center justify-center gap-2"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-package"><path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"></path><path d="M12 22V12"></path><path d="m3.3 7 7.703 4.734a2 2 0 0 0 1.994 0L20.7 7"></path><path d="m7.5 4.27 9 5.15"></path></svg>Download nexus-1.0.43782-full-bundle.zip</button></div></div><div class="flex items-center gap-3 mb-3"><div class="sec-label whitespace-nowrap">Preferences</div><div class="flex-1 h-px bg-gradient-to-r from-border to-transparent"></div></div><div class="panel divide-y divide-border"><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bell text-mid"><path d="M6 8a6 6 0 0 1 12 0c0 7 3 9 3 9H3s3-2 3-9"></path><path d="M10.3 21a1.94 1.94 0 0 0 3.4 0"></path></svg></div><div class="flex-1"><div class="text-xs font-semibold">Notifications</div><div class="text-[10px] text-dim font-mono">Real-time alert pushes</div></div><div class="rounded-full p-0.5 transition-all bg-primary shadow-glow-brand" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform translate-x-[18px]" style="width: 18px; height: 18px;"></div></div></button><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-lock text-mid"><rect width="18" height="11" x="3" y="11" rx="2" ry="2"></rect><path d="M7 11V7a5 5 0 0 1 10 0v4"></path></svg></div><div class="flex-1"><div class="text-xs font-semibold">Lock screen</div><div class="text-[10px] text-dim font-mono">Require PIN on resume</div></div><div class="rounded-full p-0.5 transition-all bg-primary shadow-glow-brand" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform translate-x-[18px]" style="width: 18px; height: 18px;"></div></div></button><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-radio text-mid"><path d="M4.9 19.1C1 15.2 1 8.8 4.9 4.9"></path><path d="M7.8 16.2c-2.3-2.3-2.3-6.1 0-8.5"></path><circle cx="12" cy="12" r="2"></circle><path d="M16.2 7.8c2.3 2.3 2.3 6.1 0 8.5"></path><path d="M19.1 4.9C23 8.8 23 15.1 19.1 19"></path></svg></div><div class="flex-1"><div class="text-xs font-semibold">Telemetry</div><div class="text-[10px] text-dim font-mono">Anonymous usage analytics</div></div><div class="rounded-full p-0.5 transition-all bg-surface-3" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform " style="width: 18px; height: 18px;"></div></div></button><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-shield text-mid"><path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"></path></svg></div><div class="flex-1"><div class="text-xs font-semibold">Strict mode</div><div class="text-[10px] text-dim font-mono">Block unverified workflows</div></div><div class="rounded-full p-0.5 transition-all bg-primary shadow-glow-brand" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform translate-x-[18px]" style="width: 18px; height: 18px;"></div></div></button><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-layers text-mid"><path d="m12.83 2.18a2 2 0 0 0-1.66 0L2.6 6.08a1 1 0 0 0 0 1.83l8.58 3.91a2 2 0 0 0 1.66 0l8.58-3.9a1 1 0 0 0 0-1.83Z"></path><path d="m22 17.65-9.17 4.16a2 2 0 0 1-1.66 0L2 17.65"></path><path d="m22 12.65-9.17 4.16a2 2 0 0 1-1.66 0L2 12.65"></path></svg></div><div class="flex-1"><div class="text-xs font-semibold">Compact density</div><div class="text-[10px] text-dim font-mono">Reduce widget spacing</div></div><div class="rounded-full p-0.5 transition-all bg-surface-3" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform " style="width: 18px; height: 18px;"></div></div></button><button class="w-full flex items-center gap-3 px-4 py-3 hover:bg-surface-2 transition-colors text-left"><div class="w-9 h-9 rounded-lg bg-surface-3 border border-border flex items-center justify-center"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-eye text-mid"><path d="M2.062 12.348a1 1 0 0 1 0-.696 10.75 10.75 0 0 1 19.876 0 1 1 0 0 1 0 .696 10.75 10.75 0 0 1-19.876 0"></path><circle cx="12" cy="12" r="3"></circle></svg></div><div class="flex-1"><div class="text-xs font-semibold">Reduced motion</div><div class="text-[10px] text-dim font-mono">Disable particle field</div></div><div class="rounded-full p-0.5 transition-all bg-surface-3" style="height: 22px; width: 40px;"><div class="rounded-full bg-white transition-transform " style="width: 18px; height: 18px;"></div></div></button></div><div class="flex items-center gap-3 mb-3"><div class="sec-label whitespace-nowrap">About</div><div class="flex-1 h-px bg-gradient-to-r from-border to-transparent"></div></div><div class="panel panel-pad font-mono text-[11px] text-mid space-y-1.5"><div class="flex justify-between"><span class="text-dim">VERSION</span><span class="text-primary-glow">v1.0.43782</span></div><div class="flex justify-between"><span class="text-dim">BUILD</span><span>2026-07-25</span></div><div class="flex justify-between"><span class="text-dim">RUNTIME</span><span>React 18 · Vite 5</span></div><div class="flex justify-between"><span class="text-dim">RENDERER</span><span>Custom SVG / Canvas</span></div><div class="flex justify-between"><span class="text-dim">AI ENGINE</span><span>Lovable AI · gemini-2.5-flash</span></div><div class="flex justify-between"><span class="text-dim">THEME</span><span>Nexus Dark · Slate/Blue</span></div></div></div></main><button class="fixed left-1/2 -translate-x-1/2 bottom-[84px] z-40 group" aria-label="Butler AI, 1 new message"><div class="relative flex items-center gap-2.5 pl-2 pr-4 py-2 rounded-full transition-all duration-300 group-hover:scale-[1.04] group-active:scale-95 animate-pulse-glow" style="background: linear-gradient(135deg, hsl(var(--surface-2) / 0.95), hsl(var(--surface-1) / 0.95)); border: 1px solid hsl(var(--signal-amber) / 0.6); backdrop-filter: blur(12px); box-shadow: 0 12px 30px -8px hsl(var(--signal-amber) / 0.55), 0 0 0 1px hsl(var(--signal-amber) / 0.2) inset;"><div class="relative w-8 h-8 rounded-full overflow-hidden ring-2 ring-primary/40 shrink-0"><img src="https://id-preview--5eebd4e3-deb9-4d23-a4f7-954681b5446b.lovable.app/assets/butler-ai-_O-cHlly.jpg" alt="" class="w-full h-full object-cover"><span class="absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 rounded-full bg-signal-green border-2 border-background"></span></div><span class="font-mono text-[10px] tracking-[0.25em] uppercase text-primary-glow whitespace-nowrap">1 new · Butler</span><svg xmlns="http://www.w3.org/2000/svg" width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-sparkles text-signal-purple"><path d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"></path><path d="M20 3v4"></path><path d="M22 5h-4"></path><path d="M4 17v2"></path><path d="M5 18H3"></path></svg><span class="absolute -top-1.5 -right-1.5 min-w-[20px] h-5 px-1.5 rounded-full bg-signal-red text-white text-[10px] font-bold font-mono flex items-center justify-center border-2 border-background shadow-lg" style="box-shadow: 0 0 12px hsl(var(--signal-red) / 0.8), 0 0 24px hsl(var(--signal-red) / 0.4);">1</span><span class="absolute -top-1.5 -right-1.5 min-w-[20px] h-5 rounded-full bg-signal-red/40 animate-ping pointer-events-none"></span></div></button><nav class="fixed bottom-0 inset-x-0 z-50 pointer-events-none"><div class="absolute -top-px inset-x-0 h-px" style="background: linear-gradient(90deg, transparent, hsl(var(--signal-pink) / 0.6), transparent); box-shadow: 0 0 12px hsl(var(--signal-pink) / 0.5);"></div><div class="pointer-events-auto mx-auto max-w-[1600px] px-3 py-2 backdrop-blur-2xl border-t border-border" style="background: hsl(var(--surface-1) / 0.92);"><div class="relative flex justify-around overflow-x-auto" style="scrollbar-width: none;"><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-gauge relative z-10 transition-colors text-dim group-hover:text-mid" style=""><path d="m12 14 4-4"></path><path d="M3.34 19a10 10 0 1 1 17.32 0"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid" style="">Overview</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-code-xml relative z-10 transition-colors text-dim group-hover:text-mid"><path d="m18 16 4-4-4-4"></path><path d="m6 8-4 4 4 4"></path><path d="m14.5 4-5 16"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">Scripts</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-message-square relative z-10 transition-colors text-dim group-hover:text-mid"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">AI Chat</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-workflow relative z-10 transition-colors text-dim group-hover:text-mid"><rect width="8" height="8" x="3" y="3" rx="2"></rect><path d="M7 11v4a2 2 0 0 0 2 2h4"></path><rect width="8" height="8" x="13" y="13" rx="2"></rect></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">Pipeline</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-globe relative z-10 transition-colors text-dim group-hover:text-mid"><circle cx="12" cy="12" r="10"></circle><path d="M12 2a14.5 14.5 0 0 0 0 20 14.5 14.5 0 0 0 0-20"></path><path d="M2 12h20"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">Crawler</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-chart-column relative z-10 transition-colors text-dim group-hover:text-mid"><path d="M3 3v16a2 2 0 0 0 2 2h16"></path><path d="M18 17V9"></path><path d="M13 17V5"></path><path d="M8 17v-3"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">Analytics</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-network relative z-10 transition-colors text-dim group-hover:text-mid" style=""><rect x="16" y="16" width="6" height="6" rx="1"></rect><rect x="2" y="16" width="6" height="6" rx="1"></rect><rect x="9" y="2" width="6" height="6" rx="1"></rect><path d="M5 16v-3a1 1 0 0 1 1-1h12a1 1 0 0 1 1 1v3"></path><path d="M12 12V8"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid" style="">Network</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-bot relative z-10 transition-colors text-dim group-hover:text-mid"><path d="M12 8V4H8"></path><rect width="16" height="12" x="4" y="8" rx="2"></rect><path d="M2 14h2"></path><path d="M20 14h2"></path><path d="M15 13v2"></path><path d="M9 13v2"></path></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">AI Core</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-terminal relative z-10 transition-colors text-dim group-hover:text-mid"><polyline points="4 17 10 11 4 5"></polyline><line x1="12" x2="20" y1="19" y2="19"></line></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors text-dim group-hover:text-mid">Logs</span></button><button class="relative flex flex-col items-center gap-1 px-2.5 py-1.5 rounded-lg min-w-[58px] transition-all shrink-0 group"><span class="absolute inset-0 rounded-lg animate-fade-in" style="background: linear-gradient(180deg, hsl(var(--signal-pink) / 0.18), hsl(var(--signal-pink) / 0.04)); border: 1px solid hsl(var(--signal-pink) / 0.4); box-shadow: 0 0 16px hsl(var(--signal-pink) / 0.35), 0 0 0 1px hsl(var(--signal-pink) / 0.15) inset;"></span><span class="absolute -top-2 left-1/2 -translate-x-1/2 h-0.5 w-7 rounded-full" style="background: hsl(var(--signal-pink)); box-shadow: 0 0 8px hsl(var(--signal-pink)), 0 0 16px hsl(var(--signal-pink) / 0.6);"></span><svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-settings relative z-10 transition-colors" style="color: hsl(var(--signal-pink)); filter: drop-shadow(0 0 6px hsl(var(--signal-pink)));"><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"></path><circle cx="12" cy="12" r="3"></circle></svg><span class="relative z-10 text-[9px] font-mono tracking-widest uppercase transition-colors " style="color: hsl(var(--signal-pink));">Settings</span></button></div></div></nav></div></div>
  
<aside id="lovable-badge" role="complementary" dir="ltr" lang="en" aria-label="Edit with Lovable" style="display: none;">
	<a id="lovable-badge-cta" target="_blank" href="https://lovable.dev/projects/5eebd4e3-deb9-4d23-a4f7-954681b5446b?utm_source=lovable-badge" rel="noopener nofollow" aria-label="Edit with Lovable">
		<span id="lovable-badge-text">Edit with</span>
		<svg xmlns="http://www.w3.org/2000/svg" width="52" height="16" fill="none" viewBox="0 0 52 16">
  <path fill="#FCFBF8" fill-rule="evenodd" d="M20.318 5.25c.643 0 1.206.14 1.69.418a2.81 2.81 0 0 1 1.118 1.191c.266.513.4 1.115.4 1.807s-.134 1.296-.4 1.812a2.81 2.81 0 0 1-1.118 1.193c-.484.278-1.047.418-1.69.418s-1.208-.14-1.695-.418a2.85 2.85 0 0 1-1.125-1.193c-.262-.516-.393-1.12-.393-1.812s.131-1.294.393-1.807a2.848 2.848 0 0 1 1.125-1.191c.487-.279 1.052-.418 1.695-.418Zm0 1.425c-.27 0-.504.076-.7.228-.193.147-.34.37-.443.67-.102.295-.153.66-.153 1.093 0 .435.05.801.153 1.1.102.3.25.524.443.676.196.147.43.22.7.22.27 0 .502-.073.694-.22.193-.152.341-.375.443-.67.103-.299.153-.667.153-1.106 0-.65-.112-1.145-.337-1.481a1.08 1.08 0 0 0-.953-.51ZM32.7 5.25c.61 0 1.127.1 1.549.3.422.197.74.48.953.849.217.368.325.809.325 1.32v2.704c0 .29.02.562.062.812.044.245.108.4.19.466V12h-1.935a5.895 5.895 0 0 1-.105-.684 7.745 7.745 0 0 1-.02-.228 2.293 2.293 0 0 1-.151.203c-.205.242-.47.437-.793.584-.32.143-.685.215-1.094.215-.406 0-.77-.08-1.094-.24a1.845 1.845 0 0 1-.756-.682 1.984 1.984 0 0 1-.27-1.045c0-.606.178-1.069.535-1.388.356-.324.87-.534 1.542-.633l1.125-.16c.225-.032.403-.074.534-.123a.622.622 0 0 0 .288-.196.549.549 0 0 0 .093-.327.65.65 0 0 0-.11-.367.702.702 0 0 0-.32-.27c-.14-.07-.31-.105-.51-.105-.32 0-.576.083-.768.251-.193.164-.298.39-.314.676h-1.923c.016-.434.147-.82.393-1.155.25-.34.596-.604 1.039-.792.442-.189.954-.283 1.535-.283Zm.99 3.498a.98.98 0 0 1-.215.14 2.49 2.49 0 0 1-.584.178l-.473.092c-.315.061-.553.156-.713.283-.155.127-.233.305-.233.534 0 .23.084.412.252.547.168.135.383.203.645.203s.494-.058.694-.173c.201-.118.355-.282.461-.49.11-.21.166-.448.166-.714v-.6Zm4.526-2.375c.065-.125.138-.243.221-.349.197-.25.437-.44.719-.571.282-.135.6-.203.952-.203.528 0 .988.138 1.377.412.389.275.688.67.896 1.186.21.512.314 1.12.314 1.824 0 .7-.107 1.309-.32 1.825-.213.512-.518.906-.915 1.18-.393.275-.854.412-1.383.412-.352 0-.667-.062-.946-.184a1.832 1.832 0 0 1-.7-.554 2.2 2.2 0 0 1-.234-.383V12h-1.843V3h1.862v3.373Zm1.284.296c-.274 0-.51.085-.707.253-.192.163-.338.397-.436.7a3.376 3.376 0 0 0-.148 1.05c0 .406.05.759.148 1.058.098.299.243.53.436.694.197.164.433.246.707.246.279 0 .512-.082.7-.246.193-.164.336-.395.43-.694.099-.3.148-.652.148-1.058 0-.405-.05-.757-.147-1.056-.095-.299-.238-.53-.43-.694a1.015 1.015 0 0 0-.7-.253Zm9.416-1.419c.602 0 1.136.131 1.604.393.466.262.829.643 1.086 1.143.263.5.394 1.097.394 1.794 0 .25-.002.449-.006.596H47.51c.018.288.071.538.164.75a1.3 1.3 0 0 0 .491.596c.214.13.465.196.757.196.319 0 .583-.082.792-.246.209-.167.34-.403.393-.706h1.862a2.48 2.48 0 0 1-.485 1.235 2.54 2.54 0 0 1-1.051.805c-.439.188-.949.283-1.53.283-.655 0-1.225-.125-1.708-.375a2.672 2.672 0 0 1-1.13-1.143c-.267-.508-.4-1.137-.4-1.887 0-.712.14-1.327.418-1.843a2.86 2.86 0 0 1 1.155-1.186c.491-.27 1.051-.405 1.678-.405Zm-.044 1.345c-.274 0-.516.068-.725.203a1.29 1.29 0 0 0-.479.59 2.045 2.045 0 0 0-.132.498h2.562a1.873 1.873 0 0 0-.138-.602 1.061 1.061 0 0 0-.418-.516 1.243 1.243 0 0 0-.67-.173Z" clip-rule="evenodd"></path>
  <path fill="#FCFBF8" d="m26.605 9.995 1.342-4.566h1.924L27.628 12h-2.07l-2.33-6.57h1.98l1.397 4.565Zm-13.013.143h2.256c1.632 0 1.421 1.837 1.418 1.861h-5.603V3h1.93v7.138Zm31.516 1.861h-1.862V3h1.862v8.999Z"></path>
  <path fill="url(#a)" fill-rule="evenodd" d="M2.7 3c1.492 0 2.7 1.192 2.7 2.663v1.012h.9c1.49 0 2.7 1.192 2.7 2.662S7.791 12 6.3 12H0V5.663C0 4.193 1.209 3 2.7 3Z" clip-rule="evenodd"></path>
  <defs>
    <radialGradient id="a" cx="0" cy="0" r="1" gradientTransform="matrix(-1.54236 7.07838 -10.231 -2.15602 4.627 5.022)" gradientUnits="userSpaceOnUse">
      <stop offset=".106" stop-color="#FE7B02"></stop>
      <stop offset=".394" stop-color="#FE3F21"></stop>
      <stop offset=".608" stop-color="#F858BC"></stop>
      <stop offset=".929" stop-color="#575ECF"></stop>
    </radialGradient>
  </defs>
</svg>


	</a>
	
	<span id="lovable-badge-divider" aria-hidden="true"></span>
	
	<button id="lovable-badge-close" aria-label="Dismiss" title="Dismiss" type="button">
		<svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" viewBox="0 0 16 16" aria-hidden="true">
			<path d="M10.646 4.646a.5.5 0 1 1 .707.708L8.707 8l2.646 2.646a.5.5 0 1 1-.707.707L8 8.707l-2.646 2.646a.5.5 0 1 1-.708-.707L7.293 8 4.646 5.354a.5.5 0 1 1 .708-.708L8 7.293l2.646-2.647Z"></path>
		</svg>
	</button>
</aside>
```
