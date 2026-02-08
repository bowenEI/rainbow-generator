<script setup lang="ts">
import { computed, onMounted, ref, watch } from "vue";
import { hsluvToHex } from "hsluv";

const colorCount = ref(6);
const saturation = ref(90);
const lightness = ref(70);
const hueBase = ref(0);
const hueSize = ref(300);

type Theme = "light" | "dark";
const theme = ref<Theme>("light");
const themeLabel = computed(() => (theme.value === "dark" ? "Dark" : "Light"));

type DisplayFormat = "hex" | "rgb" | "hsluv" | "hsv" | "cmyk";
const displayFormat = ref<DisplayFormat>("hex");
const displayOptions: Array<{ value: DisplayFormat; label: string }> = [
  { value: "hex", label: "Hex" },
  { value: "rgb", label: "RGB" },
  { value: "hsluv", label: "HSLuv" },
  { value: "hsv", label: "HSV" },
  { value: "cmyk", label: "CMYK" },
];

const clamp = (value: number, min: number, max: number) =>
  Math.min(Math.max(value, min), max);

const colors = computed(() => {
  const count = clamp(Math.round(colorCount.value), 1, 24);
  const sat = clamp(saturation.value, 0, 100);
  const light = clamp(lightness.value, 0, 100);
  const base = ((hueBase.value % 360) + 360) % 360;
  const size = clamp(hueSize.value, 0, 360);
  const step = size / count;

  return Array.from({ length: count }, (_, index) => {
    const hue = (base + step * index) % 360;
    const hex = hsluvToHex([hue, sat, light]);
    return { hue, hex, sat, light };
  });
});

const copiedValue = ref<string | null>(null);

const hexToRgb = (hex: string) => {
  const normalized = hex.replace("#", "");
  const full =
    normalized.length === 3
      ? normalized
          .split("")
          .map((char) => `${char}${char}`)
          .join("")
      : normalized;
  const value = parseInt(full, 16);
  const r = (value >> 16) & 255;
  const g = (value >> 8) & 255;
  const b = value & 255;
  return `rgb(${r}, ${g}, ${b})`;
};

const hexToRgbChannels = (hex: string) => {
  const normalized = hex.replace("#", "");
  const full =
    normalized.length === 3
      ? normalized
          .split("")
          .map((char) => `${char}${char}`)
          .join("")
      : normalized;
  const value = parseInt(full, 16);
  return {
    r: (value >> 16) & 255,
    g: (value >> 8) & 255,
    b: value & 255,
  };
};

const rgbToHsv = (r: number, g: number, b: number) => {
  const rNorm = r / 255;
  const gNorm = g / 255;
  const bNorm = b / 255;
  const max = Math.max(rNorm, gNorm, bNorm);
  const min = Math.min(rNorm, gNorm, bNorm);
  const delta = max - min;

  let h = 0;
  if (delta !== 0) {
    if (max === rNorm) {
      h = ((gNorm - bNorm) / delta) % 6;
    } else if (max === gNorm) {
      h = (bNorm - rNorm) / delta + 2;
    } else {
      h = (rNorm - gNorm) / delta + 4;
    }
    h = Math.round((h * 60 + 360) % 360);
  }

  const s = max === 0 ? 0 : Math.round((delta / max) * 100);
  const v = Math.round(max * 100);
  return { h, s, v };
};

const rgbToCmyk = (r: number, g: number, b: number) => {
  const rNorm = r / 255;
  const gNorm = g / 255;
  const bNorm = b / 255;
  const k = 1 - Math.max(rNorm, gNorm, bNorm);

  if (k >= 1) {
    return { c: 0, m: 0, y: 0, k: 100 };
  }

  const c = (1 - rNorm - k) / (1 - k);
  const m = (1 - gNorm - k) / (1 - k);
  const y = (1 - bNorm - k) / (1 - k);
  return {
    c: Math.round(c * 100),
    m: Math.round(m * 100),
    y: Math.round(y * 100),
    k: Math.round(k * 100),
  };
};

const formatColor = (color: {
  hue: number;
  hex: string;
  sat: number;
  light: number;
}) => {
  if (displayFormat.value === "rgb") {
    return hexToRgb(color.hex);
  }
  if (displayFormat.value === "hsluv") {
    const h = Math.round(color.hue);
    const s = Math.round(color.sat);
    const l = Math.round(color.light);
    return `hsluv(${h}, ${s}%, ${l}%)`;
  }
  if (displayFormat.value === "hsv") {
    const { r, g, b } = hexToRgbChannels(color.hex);
    const { h, s, v } = rgbToHsv(r, g, b);
    return `hsv(${h}, ${s}%, ${v}%)`;
  }
  if (displayFormat.value === "cmyk") {
    const { r, g, b } = hexToRgbChannels(color.hex);
    const { c, m, y, k } = rgbToCmyk(r, g, b);
    return `cmyk(${c}%, ${m}%, ${y}%, ${k}%)`;
  }
  return color.hex;
};

const copyValue = async (value: string) => {
  const markCopied = () => {
    copiedValue.value = value;
    window.setTimeout(() => {
      if (copiedValue.value === value) {
        copiedValue.value = null;
      }
    }, 1200);
  };

  if (navigator.clipboard?.writeText) {
    try {
      await navigator.clipboard.writeText(value);
      markCopied();
      return;
    } catch (error) {
      console.warn("Clipboard write failed, falling back", error);
    }
  }

  const textarea = document.createElement("textarea");
  textarea.value = value;
  textarea.setAttribute("readonly", "");
  textarea.style.position = "absolute";
  textarea.style.left = "-9999px";
  document.body.appendChild(textarea);
  textarea.select();
  document.execCommand("copy");
  document.body.removeChild(textarea);
  markCopied();
};

const ringMarkers = computed(() => {
  const size = 220;
  const center = size / 2;
  const radius = 82;

  return colors.value.map((color) => {
    const angle = ((color.hue - 90) * Math.PI) / 180;
    const x = center + radius * Math.cos(angle);
    const y = center + radius * Math.sin(angle);
    return { ...color, x, y };
  });
});

const applyTheme = (value: Theme) => {
  document.documentElement.dataset.theme = value;
};

const toggleTheme = () => {
  theme.value = theme.value === "light" ? "dark" : "light";
};

onMounted(() => {
  const stored = window.localStorage.getItem("theme");
  if (stored === "light" || stored === "dark") {
    theme.value = stored;
  } else if (window.matchMedia("(prefers-color-scheme: dark)").matches) {
    theme.value = "dark";
  }
  applyTheme(theme.value);
});

watch(theme, (value) => {
  applyTheme(value);
  window.localStorage.setItem("theme", value);
});

watch(displayFormat, () => {
  copiedValue.value = null;
});
</script>

<template>
  <div class="app">
    <header class="hero">
      <div class="hero-top">
        <p class="eyebrow">Rainbow Generator</p>
        <button
          class="theme-toggle"
          type="button"
          @click="toggleTheme"
          :aria-pressed="theme === 'dark'"
          :aria-label="theme === 'dark' ? 'Dark theme' : 'Light theme'"
          :title="theme === 'dark' ? 'Dark theme' : 'Light theme'"
        >
          <svg
            v-if="theme === 'light'"
            class="theme-icon"
            viewBox="0 0 24 24"
            aria-hidden="true"
          >
            <circle cx="12" cy="12" r="4" fill="currentColor" />
            <g stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <line x1="12" y1="2" x2="12" y2="5" />
              <line x1="12" y1="19" x2="12" y2="22" />
              <line x1="2" y1="12" x2="5" y2="12" />
              <line x1="19" y1="12" x2="22" y2="12" />
              <line x1="4.2" y1="4.2" x2="6.4" y2="6.4" />
              <line x1="17.6" y1="17.6" x2="19.8" y2="19.8" />
              <line x1="4.2" y1="19.8" x2="6.4" y2="17.6" />
              <line x1="17.6" y1="6.4" x2="19.8" y2="4.2" />
            </g>
          </svg>
          <svg v-else class="theme-icon" viewBox="0 0 24 24" aria-hidden="true">
            <path
              d="M21 14.5C19.6 16.4 17.4 17.6 15 17.6C10.9 17.6 7.6 14.3 7.6 10.2C7.6 7.8 8.8 5.6 10.7 4.2C6.5 4.7 3.2 8.3 3.2 12.7C3.2 17.5 7.1 21.4 11.9 21.4C16.3 21.4 19.9 18.1 21 14.5Z"
              fill="currentColor"
            />
          </svg>
        </button>
      </div>
      <h1>Perceptual Rainbow Palette</h1>
      <p class="subtitle">
        Generate HUSL (HSLuv) colors and inspect their positions on the hue
        ring.
      </p>
    </header>

    <main class="grid">
      <section class="panel controls">
        <h2>Controls</h2>

        <div class="control">
          <label for="count">Number of colors</label>
          <div class="control-row">
            <input
              id="count"
              v-model.number="colorCount"
              type="range"
              min="1"
              max="24"
            />
            <input v-model.number="colorCount" type="number" min="1" max="24" />
          </div>
        </div>

        <div class="control">
          <label for="saturation">Saturation</label>
          <div class="control-row">
            <input
              id="saturation"
              v-model.number="saturation"
              type="range"
              min="0"
              max="100"
            />
            <input
              v-model.number="saturation"
              type="number"
              min="0"
              max="100"
            />
          </div>
        </div>

        <div class="control">
          <label for="lightness">Lightness</label>
          <div class="control-row">
            <input
              id="lightness"
              v-model.number="lightness"
              type="range"
              min="0"
              max="100"
            />
            <input v-model.number="lightness" type="number" min="0" max="100" />
          </div>
        </div>

        <div class="control">
          <label for="hue-size">Hue size</label>
          <div class="control-row">
            <input
              id="hue-size"
              v-model.number="hueSize"
              type="range"
              min="0"
              max="360"
            />
            <input v-model.number="hueSize" type="number" min="0" max="360" />
          </div>
          <p class="helper">Total degrees covered on the hue wheel.</p>
        </div>

        <div class="control">
          <label for="hue-base">Hue base</label>
          <div class="control-row">
            <input
              id="hue-base"
              v-model.number="hueBase"
              type="range"
              min="0"
              max="360"
            />
            <input v-model.number="hueBase" type="number" min="0" max="360" />
          </div>
          <p class="helper">Starting angle on the 0-360 hue wheel.</p>
        </div>
      </section>

      <section class="panel preview">
        <div class="preview-header">
          <div>
            <h2>Palette</h2>
            <fieldset class="format-fieldset">
              <legend>Format</legend>
              <div class="format-options">
                <label
                  v-for="option in displayOptions"
                  :key="option.value"
                  class="format-option"
                >
                  <input
                    v-model="displayFormat"
                    type="radio"
                    name="display-format"
                    :value="option.value"
                  />
                  <span>{{ option.label }}</span>
                </label>
              </div>
            </fieldset>
          </div>
        </div>

        <div class="palette">
          <button
            v-for="(color, index) in colors"
            :key="`${color.hex}-${index}`"
            class="swatch"
            type="button"
            :style="{ backgroundColor: color.hex }"
            :data-copied="copiedValue === formatColor(color) ? 'true' : 'false'"
            :aria-label="`Copy ${formatColor(color)} to clipboard`"
            :title="`Click to copy ${formatColor(color)}`"
            @click="copyValue(formatColor(color))"
          >
            <span class="swatch-label">{{ formatColor(color) }}</span>
          </button>
        </div>

        <div class="hue-ring">
          <div class="ring"></div>
          <svg viewBox="0 0 220 220" aria-hidden="true">
            <circle cx="110" cy="110" r="82" class="ring-track" />
            <circle
              v-for="(marker, index) in ringMarkers"
              :key="`${marker.hex}-${index}`"
              :cx="marker.x"
              :cy="marker.y"
              r="6"
              :fill="marker.hex"
              class="ring-dot"
            />
          </svg>
        </div>
      </section>
    </main>
  </div>
</template>
