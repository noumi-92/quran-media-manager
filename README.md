# Quran Educators Academy — Media Manager

A complete advertising toolkit that generates ready-to-post social media ad prompts using ChatGPT. Upload your course images and logo, select your options, and get a professional ChatGPT prompt — no design skills needed.

## What It Does

1. You pick: output type, language, course/category, template, reference image
2. Tool **auto-selects** visual settings (color theme, typography, layout, lighting, background, story) via heatmap rotation — or you can pick manually
3. Tool generates a **ChatGPT prompt** + **Facebook caption** optimized for your selections
4. You upload course image + logo (+ optional reference image) to ChatGPT
5. ChatGPT generates a complete ad with course image, logo, text, and footer

## Brand Info

| Field | Value |
|-------|-------|
| Brand Name | Quran Educators Academy |
| Website | quraneducatorsacademy.blogspot.com |
| WhatsApp | +923344878692 |
| YouTube | @QuranEducatorsAcademy |
| Facebook | quraneducatorsacademy |
| Android App | [Google Play](https://play.google.com/store/apps/details?id=com.nfapps.find_my_tutor) |

## Files

| File | Purpose |
|------|---------|
| `media_manager.html` | Mobile-friendly web version — opens in any browser |
| `brand.json` | Brand data + rotation dimensions (color themes, typography, layouts, etc.) |
| `products.json` | All course data with topics, AI settings, benefits, knowledge |
| `usage.php` | Server-side heatmap tracking (reads/writes `usage_log.json`) |
| `brand_cheatsheet.txt` | Condensed brand guide for ChatGPT Project |
| `assets/logo.png` | Brand logo |
| `assets/courses/` | Course images and screenshots |

## Quick Start

Open `media_manager.html` in any browser. No installation needed.

For heatmap tracking, host on a PHP-enabled server (e.g. XAMPP, LiveServer with PHP).

---

# Workflows

## Course Post Workflow

Showcase a single course. Upload course image + logo.

```
Output Type: Course Post
  → Language: English / Urdu
    → Select Course
      → Select Template
        → Reference Image? (Yes / No)
          IF YES:
            → Select Text Density
              → GENERATE (with Facebook caption)
          IF NO:
            → Auto-pick 6 rotation settings via heatmap
              → Select Text Density
                → GENERATE (with Facebook caption)
```

## Educational Post Workflow

Islamic knowledge content without course image. Upload logo only.

```
Output Type: Educational Post
  → Language: English / Urdu
    → Select Category (Tajweed Tips, Quran Knowledge, etc.)
      → Select Template
        → Reference Image? (Yes / No)
          IF YES:
            → Enter Topic / Headline
              → Select Text Density
                → GENERATE (with Facebook caption)
          IF NO:
            → Auto-pick 6 rotation settings via heatmap
              → Enter Topic / Headline
                → Select Text Density
                  → GENERATE (with Facebook caption)
```

## Multi-Course Workflow

Course collection, learning path, or catalog ad with 2–4 courses.

```
Output Type: Multi-Course Post
  → Language: English / Urdu
    → How Many Courses? (2 / 3 / 4)
      → Pick Courses
        → Select Template
          → Reference Image? (Yes / No)
            IF YES:
              → Select Text Density
                → GENERATE (with Facebook caption)
            IF NO:
              → Auto-pick 6 rotation settings via heatmap
                → Select Text Density
                  → GENERATE (with Facebook caption)
```

---

# Key Behaviors

## Heatmap Auto-Rotation

When "No reference image" is selected, the tool **automatically picks** visual settings using a weighted random system:
- Tracks how many times each option has been used
- Favors least-used options for variety
- Shows "Auto-Selected Visual Settings" summary on output screen
- Falls back to `localStorage` when PHP server is unavailable

## Rotation Dimensions (6 settings)

| Dimension | Options |
|-----------|---------|
| Color Theme | Islamic Green+Gold, Deep Teal+Gold, Navy+Gold, etc. (10 options) |
| Typography | Modern Sans, Classic Serif, Arabic Calligraphy, etc. (6 options) |
| Layout | Centered, Left-Right Split, Diagonal Cut, etc. (9 options) |
| Camera + Lighting | Eye Level, Golden Hour, Lantern Glow, etc. (7+7 options) |
| Background + Story | Mosque Interior, Geometric Pattern, Morning Recitation, etc. (10+12 options) |

## Reference Image

- Asked **right after** template selection (before rotation settings)
- When **Yes**: All 6 rotation settings are skipped — ChatGPT follows the reference image's layout, composition, colors, lighting, and visual style
- When **No**: Rotation settings are auto-picked via heatmap
- Works for all 3 output types (Course, Educational, Multi-Course)

## Language Selection

- Asked right after output type selection
- **English** (default): Standard English text on ads
- **Urdu** (اردو): All text in Urdu script with specific rules:
  - **Headings/CTA**: Decorative Urdu display font (Jameel Noori Nastaleeq Kasheeda or similar)
  - **Body text**: Jamil Noori Nastaleeq
  - **Course names, CTA buttons, brand name, website** stay in **English**
  - Clean Urdu only — no extra dots, zabar, zeer, pesh, or calligraphic symbols
  - Standard modern Urdu spelling, not archaic/poetic diacritics

## Footer

Every ad includes a clean footer bar at the bottom:
- Left: Website icon + `quraneducatorsacademy.blogspot.com`
- Center: App icon + "Download the App" (optional)
- Right: WhatsApp icon + `+923344878692`

## Facebook Caption

Every generated output includes a ready-to-post Facebook caption with:
- Bismillah or Islamic greeting as hook
- Course name or topic with benefits
- Key points with ✅ bullet points
- Engagement question
- "Enroll Now" / "Install Now" + "Share" CTAs
- Follow @QuranEducatorsAcademy CTA
- App download CTA
- Hashtags specific to the course/category
- Emojis throughout (emojis go in caption only, not on image)

## Text Density

| Level | What It Includes | Max Lines |
|-------|-----------------|-----------|
| Minimal | Headline + CTA only | 2 |
| Standard | Headline + subheadline + CTA | 3 |
| Detailed | Headline + subheadline + 2 body lines + CTA | 4 |
| Rich | Headline + subheadline + 4 body lines + CTA | 5 |

## Educational Categories

| Code | Name | Personality |
|------|------|-------------|
| QE-TT | Tajweed Tips | Practical rules, pronunciation guides, clear examples |
| QE-QK | Quran Knowledge | Tafsir insights, verse explanations, scholarly |
| QE-IP | Islamic Principles | Core beliefs, Pillars, foundational teachings |
| QE-HW | Hadith & Wisdom | Quotation style, elegant calligraphy, scholarly |
| QE-SL | Spiritual Living | Daily practices, dua, azkar, reflective |
| QE-KS | Kids Special | Fun, colorful, age-appropriate, engaging |
| QE-AC | App Features | Tech-forward, modern, app screenshots |
| QE-TS | Testimonials | Student stories, success, community |
| QE-SE | Seasonal (Ramadan/Eid) | Timely, festive, spiritual atmosphere |

---

# Features

- **Heatmap Auto-Rotation**: Smart randomization ensures visual variety across posts
- **6 Rotation Dimensions**: Color Theme, Typography, Layout, Camera+Lighting, Background+Story
- **Reference Image Control**: When provided, all rotation instructions are replaced with "follow the reference"
- **Language Support**: English (default) and Urdu with correct Nastaleeq font instructions
- **Text Density**: Control how much text appears — Minimal to Rich
- **Multi-Course**: Create collection ads with 2, 3, or 4 courses
- **Facebook Caption**: Auto-generated caption with Islamic engagement hooks, hashtags, CTAs
- **Footer**: Every ad includes website, app download, and WhatsApp with icons at the bottom
- **JSON Data**: Course and brand data in structured JSON for easy updates

---

# Courses

| Course | Level | Description |
|--------|-------|-------------|
| Basic Islamic Concepts | Foundation | Articles of Faith, Pillars of Islam, Ethics, Fiqh |
| Elementary Quran Reading | Beginner | Arabic letters, Makharij, Harakat, Basic Tajweed |
| Memorizing Quran (Hifz) | Advanced | Personalized schedules, revision techniques, assessment |
| Quran Course for Kids | Kids | Fun interactive lessons, age-appropriate, COPPA compliant |
| Tajweed ul Quran | Intermediate | Comprehensive rules, pronunciation, fluency training |
| Advanced Quran Studies | Advanced | Interpretation, recitation styles, thematic study |

---

# Adapting for Another Brand

## Step 1: Update `brand.json`

Replace all rotation dimensions with brand-specific options:
- `colorThemes`: Brand color palettes
- `typography`: Font styles that match brand personality
- `layouts`: Composition styles
- `cameras`: Photography angles
- `lightings`: Lighting moods
- `backgrounds`: Background textures/colors
- `visualStories`: Lifestyle contexts
- `categories`: Content categories for educational posts
- `textDensity`: Keep as-is (universal)

## Step 2: Update `products.json`

Add/replace courses/products with the new brand's data. Each item needs:
- Basic: id, name, tagline, labels, category_code
- Enhanced: topics, knowledge, ai settings, benefits, assets

## Step 3: Update Footer Info

In `media_manager.html`, search and replace:
- `quraneducatorsacademy.blogspot.com` → new website
- `+923344878692` → new WhatsApp number
- `Quran Educators Academy` → new brand name
- `@QuranEducatorsAcademy` → new social handle

## Step 4: Update Assets

- Replace `assets/logo.png` with new brand logo
- Replace course images in `assets/courses/`

## Step 5: Host

1. Place all files in a PHP-enabled web directory
2. Open `media_manager.html` in browser
3. Heatmap tracking works automatically via `usage.php`
