# Inside 3D Effect - Complete Implementation Guide

A comprehensive guide to creating deep, inset 3D effects on dark backgrounds with soft minimal aesthetics.

## Table of Contents
1. [Overview](#overview)
2. [Core Concepts](#core-concepts)
3. [CSS Setup](#css-setup)
4. [Implementation Examples](#implementation-examples)
5. [Advanced Techniques](#advanced-techniques)
6. [Customization](#customization)

## Overview

The "Inside 3D Effect" creates the illusion of elements being carved into or sunken below the surface. This effect combines:
- Multiple shadow layers for depth
- Vertical line patterns for texture
- Soft radial glows for lighting
- Minimal color palette (black + accent)

### Visual Characteristics
- **Depth**: Elements appear recessed into the background
- **Lighting**: Soft glows emanate from within
- **Texture**: Vertical lines add dimensionality
- **Minimalism**: Clean, uncluttered aesthetic

---

## Core Concepts

### 1. Shadow Layering
The key to realistic depth is using multiple `box-shadow` layers:

```css
box-shadow: 
  inset 0 8px 24px rgba(0, 0, 0, 0.95),    /* Deep inner shadow */
  inset 0 2px 4px rgba(0, 0, 0, 0.8),      /* Mid-level shadow */
  inset 0 1px 1px rgba(255, 255, 255, 0.03), /* Top highlight */
  0 1px 0 rgba(255, 255, 255, 0.03);       /* Bottom edge light */
```


### 2. Vertical Line Pattern
Creates texture and depth perception:

```tsx
<div className="absolute inset-0 opacity-20">
  {[...Array(20)].map((_, i) => (
    <div 
      key={i}
      className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
      style={{ left: `${(i + 1) * 5}%` }}
    />
  ))}
</div>
```

**Parameters:**
- `Array(20)` - Number of lines (density)
- `* 5%` - Spacing between lines
- `opacity-20` - Overall pattern visibility
- `via-white/10` - Line brightness

### 3. Radial Glow Effect
Soft lighting from center:

```tsx
<div className="absolute inset-0 bg-gradient-radial from-orange-500/20 via-orange-500/5 to-transparent blur-3xl"></div>
```

**Parameters:**
- `from-orange-500/20` - Center intensity
- `via-orange-500/5` - Mid-point fade
- `blur-3xl` - Softness level

---

## CSS Setup

Add these utility classes to your `globals.css`:

```css
@layer components {
  /* Medium depth inset - for cards and containers */
  .glass-3d-sunken {
    @apply bg-black/50 backdrop-blur-sm border border-white/5;
    box-shadow: 
      inset 0 8px 24px rgba(0, 0, 0, 0.95), 
      inset 0 2px 4px rgba(0, 0, 0, 0.8),
      inset 0 1px 1px rgba(255, 255, 255, 0.03),
      0 1px 0 rgba(255, 255, 255, 0.03);
  }

  /* Deep inset - for nested elements */
  .container-3d-sunken {
    @apply bg-black/70 border border-white/5;
    box-shadow: 
      inset 0 24px 80px rgba(0, 0, 0, 0.98),
      inset 0 4px 12px rgba(0, 0, 0, 0.9),
      inset 0 1px 2px rgba(255, 255, 255, 0.03);
  }

  /* Radial gradient utility */
  .bg-gradient-radial {
    background: radial-gradient(circle, var(--tw-gradient-stops));
  }
}
```


---

## Implementation Examples

### Example 1: Basic 3D Card

Simple card with inset effect:

```tsx
export function Basic3DCard() {
  return (
    <div className="p-8 glass-3d-sunken rounded-3xl">
      <h3 className="text-white font-bold text-xl">Card Title</h3>
      <p className="text-white/60 mt-2">Card content goes here</p>
    </div>
  );
}
```

**Result:** A card that appears carved into the surface.

---

### Example 2: Card with Vertical Lines

Add texture with line pattern:

```tsx
export function TexturedCard() {
  return (
    <div className="relative p-8 glass-3d-sunken rounded-3xl overflow-hidden">
      {/* Vertical Lines Background */}
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      {/* Content */}
      <div className="relative space-y-4">
        <h3 className="text-white font-bold text-xl">Textured Card</h3>
        <p className="text-white/60">With vertical line pattern</p>
      </div>
    </div>
  );
}
```

**Key Points:**
- `overflow-hidden` prevents lines from extending outside
- `relative` on content ensures it sits above lines
- Adjust `Array(12)` for more/fewer lines

---

### Example 3: Card with Center Glow

Add soft lighting effect:

```tsx
export function GlowCard() {
  return (
    <div className="relative p-8 glass-3d-sunken rounded-3xl overflow-hidden">
      {/* Vertical Lines */}
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      {/* Center Glow */}
      <div className="absolute inset-0 bg-gradient-radial from-orange-500/10 via-transparent to-transparent"></div>

      {/* Content */}
      <div className="relative space-y-4">
        <h3 className="text-white font-bold text-xl">Glowing Card</h3>
        <p className="text-white/60">With center spotlight</p>
      </div>
    </div>
  );
}
```


---

### Example 4: Nested 3D Container

Deep inset with multiple layers:

```tsx
export function NestedContainer() {
  return (
    <div className="relative glass-3d-sunken rounded-[4rem] p-12 overflow-hidden">
      {/* Outer Lines */}
      <div className="absolute inset-0 opacity-25">
        {[...Array(30)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/12 to-transparent"
            style={{ left: `${(i + 1) * 3.33}%` }}
          />
        ))}
      </div>

      {/* Outer Glow */}
      <div className="absolute inset-0 bg-gradient-radial from-orange-500/15 via-orange-500/5 to-transparent blur-3xl"></div>

      {/* Inner Container */}
      <div className="relative container-3d-sunken rounded-[3rem] p-16 min-h-[400px] overflow-hidden">
        {/* Inner Lines */}
        <div className="absolute inset-0 opacity-20">
          {[...Array(20)].map((_, i) => (
            <div 
              key={i}
              className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/8 to-transparent"
              style={{ left: `${(i + 1) * 5}%` }}
            />
          ))}
        </div>

        {/* Inner Glow */}
        <div className="absolute inset-0 bg-gradient-radial from-orange-500/20 via-transparent to-transparent"></div>

        {/* Content */}
        <div className="relative text-center">
          <h2 className="text-4xl font-black text-white">Deep Inset</h2>
          <p className="text-white/50 mt-4">Multi-layered 3D effect</p>
        </div>
      </div>
    </div>
  );
}
```

**Layering Strategy:**
1. Outer container: `glass-3d-sunken` (medium depth)
2. Inner container: `container-3d-sunken` (deep depth)
3. Each layer has its own lines and glow
4. Creates dramatic depth perception

---

### Example 5: Interactive Card with Hover

Add hover effects:

```tsx
export function InteractiveCard() {
  return (
    <div className="group relative p-8 glass-3d-sunken rounded-3xl overflow-hidden transition-all duration-500 hover:border-orange-500/20">
      {/* Vertical Lines */}
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      {/* Glow - appears on hover */}
      <div className="absolute inset-0 bg-gradient-radial from-orange-500/0 via-transparent to-transparent group-hover:from-orange-500/10 transition-all duration-500"></div>

      {/* Icon Container */}
      <div className="relative w-14 h-14 container-3d-sunken rounded-2xl flex items-center justify-center mb-4 overflow-hidden">
        {/* Icon Glow */}
        <div className="absolute inset-0 bg-gradient-radial from-orange-500/0 via-transparent to-transparent group-hover:from-orange-500/30 transition-opacity duration-500"></div>
        <span className="relative text-2xl">🎯</span>
      </div>

      {/* Content */}
      <div className="relative">
        <h3 className="text-white font-bold text-xl">Interactive</h3>
        <p className="text-white/50 text-sm mt-2">Hover to see effect</p>
      </div>
    </div>
  );
}
```

**Hover Features:**
- Border color change on hover
- Glow intensity increases
- Icon container lights up
- Smooth transitions


---

### Example 6: Form Input with 3D Effect

Sunken input fields:

```tsx
export function Input3D({ placeholder }: { placeholder: string }) {
  return (
    <input
      type="text"
      placeholder={placeholder}
      className="w-full px-4 py-3 container-3d-sunken rounded-xl text-white placeholder-white/30 focus:outline-none focus:border-orange-500/30 transition-colors"
    />
  );
}

// Usage in form
export function Form3D() {
  return (
    <div className="relative glass-3d-sunken rounded-3xl p-8 overflow-hidden">
      {/* Background Lines */}
      <div className="absolute inset-0 opacity-10">
        {[...Array(15)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 6.66}%` }}
          />
        ))}
      </div>

      {/* Form Content */}
      <div className="relative space-y-4">
        <Input3D placeholder="Your Name" />
        <Input3D placeholder="Email Address" />
        <button className="w-full py-3 bg-gradient-to-r from-orange-500 to-orange-600 rounded-xl text-white font-bold hover:from-orange-600 hover:to-orange-700 transition-all shadow-lg shadow-orange-500/25">
          Submit
        </button>
      </div>
    </div>
  );
}
```

---

### Example 7: Phone Mockup with 3D Effect

Complete device mockup:

```tsx
export function PhoneMockup3D() {
  return (
    <div className="relative mx-auto w-[380px] h-[680px] rounded-[3rem] glass-3d-sunken p-8">
      {/* Outer Vertical Lines */}
      <div className="absolute inset-0 rounded-[3rem] overflow-hidden opacity-30">
        {[...Array(20)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 5}%` }}
          />
        ))}
      </div>

      {/* Outer Glow */}
      <div className="absolute inset-0 rounded-[3rem] bg-gradient-radial from-orange-500/5 via-transparent to-transparent"></div>

      {/* Phone Screen */}
      <div className="relative w-full h-full bg-black/80 rounded-[2.5rem] border border-white/5 p-6">
        {/* Screen Content Container */}
        <div className="relative aspect-square container-3d-sunken rounded-3xl overflow-hidden">
          {/* Inner Lines */}
          <div className="absolute inset-0">
            {[...Array(15)].map((_, i) => (
              <div 
                key={i}
                className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/5 to-transparent"
                style={{ left: `${(i + 1) * 6.66}%` }}
              />
            ))}
          </div>
          
          {/* Center Glow */}
          <div className="absolute inset-0 flex items-center justify-center">
            <div className="w-32 h-32 bg-orange-500/20 rounded-full blur-3xl"></div>
          </div>
          
          {/* Content */}
          <div className="relative z-10 w-full h-full flex items-center justify-center">
            <span className="text-6xl">📍</span>
          </div>
        </div>
      </div>

      {/* Ambient Glow */}
      <div className="absolute inset-0 -z-10">
        <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-orange-500/10 rounded-full blur-[100px]"></div>
      </div>
    </div>
  );
}
```


---

## Advanced Techniques

### 1. Dynamic Line Density

Create responsive line patterns:

```tsx
function DynamicLines({ density = 'medium' }: { density?: 'low' | 'medium' | 'high' }) {
  const lineCount = {
    low: 10,
    medium: 20,
    high: 40
  }[density];

  const spacing = 100 / (lineCount + 1);

  return (
    <div className="absolute inset-0 opacity-20">
      {[...Array(lineCount)].map((_, i) => (
        <div 
          key={i}
          className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
          style={{ left: `${(i + 1) * spacing}%` }}
        />
      ))}
    </div>
  );
}

// Usage
<div className="glass-3d-sunken rounded-3xl p-8 overflow-hidden">
  <DynamicLines density="high" />
  {/* Content */}
</div>
```

---

### 2. Animated Glow Effect

Pulsing center glow:

```tsx
export function PulsingGlowCard() {
  return (
    <div className="relative p-8 glass-3d-sunken rounded-3xl overflow-hidden">
      {/* Vertical Lines */}
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      {/* Animated Glow */}
      <div className="absolute inset-0 bg-gradient-radial from-orange-500/20 via-orange-500/5 to-transparent animate-pulse"></div>

      {/* Content */}
      <div className="relative">
        <h3 className="text-white font-bold text-xl">Pulsing Effect</h3>
        <p className="text-white/60 mt-2">Animated center glow</p>
      </div>
    </div>
  );
}
```

---

### 3. Multi-Color Glow

Different accent colors:

```tsx
export function MultiColorGlow({ color = 'orange' }: { color?: 'orange' | 'blue' | 'purple' }) {
  const glowColors = {
    orange: 'from-orange-500/20 via-orange-500/5',
    blue: 'from-blue-500/20 via-blue-500/5',
    purple: 'from-purple-500/20 via-purple-500/5'
  };

  return (
    <div className="relative p-8 glass-3d-sunken rounded-3xl overflow-hidden">
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      <div className={`absolute inset-0 bg-gradient-radial ${glowColors[color]} to-transparent`}></div>

      <div className="relative">
        <h3 className="text-white font-bold text-xl">{color} Glow</h3>
      </div>
    </div>
  );
}
```

---

### 4. Spotlight Effect

Directional lighting:

```tsx
export function SpotlightCard() {
  return (
    <div className="relative p-8 glass-3d-sunken rounded-3xl overflow-hidden">
      {/* Vertical Lines */}
      <div className="absolute inset-0 opacity-20">
        {[...Array(12)].map((_, i) => (
          <div 
            key={i}
            className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
            style={{ left: `${(i + 1) * 8.33}%` }}
          />
        ))}
      </div>

      {/* Top-Left Spotlight */}
      <div className="absolute top-0 left-0 w-64 h-64 bg-gradient-radial from-orange-500/30 via-orange-500/10 to-transparent blur-3xl -translate-x-1/4 -translate-y-1/4"></div>

      {/* Bottom-Right Accent */}
      <div className="absolute bottom-0 right-0 w-48 h-48 bg-gradient-radial from-orange-500/20 via-transparent to-transparent blur-2xl translate-x-1/4 translate-y-1/4"></div>

      {/* Content */}
      <div className="relative">
        <h3 className="text-white font-bold text-xl">Spotlight</h3>
        <p className="text-white/60 mt-2">Directional lighting</p>
      </div>
    </div>
  );
}
```


---

## Customization

### Adjusting Depth

**Shallow Inset:**
```css
.glass-3d-shallow {
  @apply bg-black/40 border border-white/5;
  box-shadow: 
    inset 0 4px 12px rgba(0, 0, 0, 0.8),
    inset 0 1px 2px rgba(0, 0, 0, 0.6),
    0 1px 0 rgba(255, 255, 255, 0.02);
}
```

**Extra Deep Inset:**
```css
.glass-3d-extra-deep {
  @apply bg-black/80 border border-white/5;
  box-shadow: 
    inset 0 32px 100px rgba(0, 0, 0, 0.99),
    inset 0 8px 20px rgba(0, 0, 0, 0.95),
    inset 0 2px 4px rgba(255, 255, 255, 0.02);
}
```

---

### Line Pattern Variations

**Horizontal Lines:**
```tsx
{[...Array(15)].map((_, i) => (
  <div 
    key={i}
    className="absolute left-0 right-0 h-[1px] bg-gradient-to-r from-transparent via-white/10 to-transparent"
    style={{ top: `${(i + 1) * 6.66}%` }}
  />
))}
```

**Grid Pattern:**
```tsx
{/* Vertical Lines */}
{[...Array(10)].map((_, i) => (
  <div 
    key={`v-${i}`}
    className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
    style={{ left: `${(i + 1) * 10}%` }}
  />
))}

{/* Horizontal Lines */}
{[...Array(10)].map((_, i) => (
  <div 
    key={`h-${i}`}
    className="absolute left-0 right-0 h-[1px] bg-gradient-to-r from-transparent via-white/10 to-transparent"
    style={{ top: `${(i + 1) * 10}%` }}
  />
))}
```

**Diagonal Lines:**
```tsx
{[...Array(20)].map((_, i) => (
  <div 
    key={i}
    className="absolute w-[1px] h-[200%] bg-gradient-to-b from-transparent via-white/10 to-transparent origin-top-left"
    style={{ 
      left: `${i * 5}%`,
      transform: 'rotate(45deg)',
      transformOrigin: 'top left'
    }}
  />
))}
```

---

### Glow Variations

**Soft Diffused Glow:**
```tsx
<div className="absolute inset-0 bg-gradient-radial from-orange-500/10 via-orange-500/3 to-transparent blur-[100px]"></div>
```

**Sharp Focused Glow:**
```tsx
<div className="absolute inset-0 bg-gradient-radial from-orange-500/40 via-orange-500/10 to-transparent blur-xl"></div>
```

**Multi-Point Glow:**
```tsx
<>
  <div className="absolute top-1/4 left-1/4 w-32 h-32 bg-orange-500/30 rounded-full blur-3xl"></div>
  <div className="absolute top-3/4 right-1/4 w-24 h-24 bg-orange-500/20 rounded-full blur-2xl"></div>
  <div className="absolute bottom-1/4 left-1/2 w-20 h-20 bg-orange-500/15 rounded-full blur-xl"></div>
</>
```

---

### Color Schemes

**Blue Accent:**
```tsx
// Glow
<div className="absolute inset-0 bg-gradient-radial from-blue-500/20 via-blue-500/5 to-transparent"></div>

// Lines
<div className="bg-gradient-to-b from-transparent via-blue-400/10 to-transparent"></div>

// Border
<div className="border-blue-500/20"></div>
```

**Purple Accent:**
```tsx
// Glow
<div className="absolute inset-0 bg-gradient-radial from-purple-500/20 via-purple-500/5 to-transparent"></div>

// Lines
<div className="bg-gradient-to-b from-transparent via-purple-400/10 to-transparent"></div>

// Border
<div className="border-purple-500/20"></div>
```

**Green Accent:**
```tsx
// Glow
<div className="absolute inset-0 bg-gradient-radial from-emerald-500/20 via-emerald-500/5 to-transparent"></div>

// Lines
<div className="bg-gradient-to-b from-transparent via-emerald-400/10 to-transparent"></div>

// Border
<div className="border-emerald-500/20"></div>
```


---

## Best Practices

### 1. Layer Order
Always maintain this stacking order:
```tsx
<div className="relative">
  {/* 1. Background lines (lowest) */}
  <div className="absolute inset-0 opacity-20">{/* lines */}</div>
  
  {/* 2. Glow effects */}
  <div className="absolute inset-0 bg-gradient-radial...">{/* glow */}</div>
  
  {/* 3. Content (highest) */}
  <div className="relative">{/* content */}</div>
</div>
```

### 2. Performance Optimization

**Use CSS transforms for animations:**
```tsx
// Good ✓
<div className="transition-transform hover:scale-105"></div>

// Avoid ✗
<div className="transition-all hover:w-full"></div>
```

**Limit blur effects:**
```tsx
// Use sparingly - expensive
<div className="blur-3xl"></div>

// Better for multiple elements
<div className="blur-xl"></div>
```

**Reduce line count on mobile:**
```tsx
<div className="absolute inset-0 opacity-20">
  {[...Array(window.innerWidth < 768 ? 10 : 20)].map((_, i) => (
    <div key={i} /* ... */ />
  ))}
</div>
```

### 3. Accessibility

**Ensure sufficient contrast:**
```tsx
// Text on 3D background
<p className="text-white/70">Good contrast</p>  // ✓
<p className="text-white/20">Poor contrast</p>  // ✗
```

**Provide focus states:**
```tsx
<button className="glass-3d-sunken focus:ring-2 focus:ring-orange-500 focus:outline-none">
  Click me
</button>
```

### 4. Responsive Design

**Adjust padding on mobile:**
```tsx
<div className="p-4 md:p-8 lg:p-12 glass-3d-sunken rounded-3xl">
  {/* Content */}
</div>
```

**Scale border radius:**
```tsx
<div className="rounded-2xl md:rounded-3xl lg:rounded-[4rem] glass-3d-sunken">
  {/* Content */}
</div>
```

**Reduce effects on small screens:**
```tsx
<div className="glass-3d-sunken rounded-3xl p-8 overflow-hidden">
  {/* Show lines only on larger screens */}
  <div className="hidden md:block absolute inset-0 opacity-20">
    {[...Array(20)].map((_, i) => (
      <div key={i} /* ... */ />
    ))}
  </div>
  
  {/* Content */}
</div>
```

---

## Common Patterns

### Pattern 1: Feature Card Grid

```tsx
export function FeatureGrid() {
  const features = [
    { icon: '🎯', title: 'Feature 1', desc: 'Description' },
    { icon: '⚡', title: 'Feature 2', desc: 'Description' },
    { icon: '🚀', title: 'Feature 3', desc: 'Description' },
  ];

  return (
    <div className="grid md:grid-cols-3 gap-6">
      {features.map((feature, i) => (
        <div key={i} className="group relative p-8 glass-3d-sunken rounded-3xl overflow-hidden hover:border-orange-500/20 transition-all duration-500">
          <div className="absolute inset-0 opacity-20">
            {[...Array(12)].map((_, j) => (
              <div 
                key={j}
                className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
                style={{ left: `${(j + 1) * 8.33}%` }}
              />
            ))}
          </div>
          
          <div className="absolute inset-0 bg-gradient-radial from-orange-500/0 via-transparent to-transparent group-hover:from-orange-500/5 transition-all duration-500"></div>
          
          <div className="relative space-y-4">
            <div className="w-14 h-14 container-3d-sunken rounded-2xl flex items-center justify-center text-2xl">
              {feature.icon}
            </div>
            <h3 className="text-white font-bold text-xl">{feature.title}</h3>
            <p className="text-white/50 text-sm">{feature.desc}</p>
          </div>
        </div>
      ))}
    </div>
  );
}
```

### Pattern 2: Hero Section with Showcase

```tsx
export function HeroShowcase() {
  return (
    <section className="max-w-7xl mx-auto px-6 py-32">
      <div className="relative max-w-4xl mx-auto">
        <div className="relative glass-3d-sunken rounded-[4rem] p-16 overflow-hidden">
          <div className="absolute inset-0 opacity-25">
            {[...Array(35)].map((_, i) => (
              <div 
                key={i}
                className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/12 to-transparent"
                style={{ left: `${(i + 1) * 2.85}%` }}
              />
            ))}
          </div>

          <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-gradient-radial from-orange-500/20 via-orange-500/5 to-transparent blur-3xl"></div>

          <div className="relative container-3d-sunken rounded-[3rem] p-20 min-h-[500px] flex items-center justify-center overflow-hidden">
            <div className="absolute inset-0 opacity-20">
              {[...Array(25)].map((_, i) => (
                <div 
                  key={i}
                  className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/8 to-transparent"
                  style={{ left: `${(i + 1) * 4}%` }}
                />
              ))}
            </div>

            <div className="relative text-center space-y-8">
              <h1 className="text-6xl font-black text-white">
                Your Headline
              </h1>
              <p className="text-white/50 text-xl">
                Your description text
              </p>
            </div>
          </div>
        </div>

        <div className="absolute inset-0 -z-10">
          <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[700px] h-[700px] bg-orange-500/10 rounded-full blur-[120px]"></div>
        </div>
      </div>
    </section>
  );
}
```


### Pattern 3: Comparison Section

```tsx
export function ComparisonSection() {
  const comparisons = [
    { old: 'Old way', new: 'New way' },
    { old: 'Problem A', new: 'Solution A' },
    { old: 'Issue B', new: 'Fix B' },
  ];

  return (
    <div className="space-y-4">
      {comparisons.map((item, i) => (
        <div key={i} className="grid md:grid-cols-2 gap-8">
          {/* Old/Problem Side */}
          <div className="relative p-6 glass-3d-sunken rounded-2xl overflow-hidden">
            <div className="absolute inset-0 opacity-10">
              {[...Array(10)].map((_, j) => (
                <div 
                  key={j}
                  className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
                  style={{ left: `${(j + 1) * 10}%` }}
                />
              ))}
            </div>
            <p className="relative text-white/50 font-medium">{item.old}</p>
          </div>

          {/* New/Solution Side */}
          <div className="relative p-6 glass-3d-sunken rounded-2xl overflow-hidden">
            <div className="absolute inset-0 opacity-10">
              {[...Array(10)].map((_, j) => (
                <div 
                  key={j}
                  className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-orange-500/20 to-transparent"
                  style={{ left: `${(j + 1) * 10}%` }}
                />
              ))}
            </div>
            <div className="absolute inset-0 bg-gradient-radial from-orange-500/10 via-transparent to-transparent"></div>
            <p className="relative text-orange-500 font-bold">{item.new}</p>
          </div>
        </div>
      ))}
    </div>
  );
}
```

---

## Troubleshooting

### Issue: Lines not visible
**Solution:** Check opacity and z-index
```tsx
// Ensure lines are visible
<div className="absolute inset-0 opacity-20 z-0">
  {/* lines */}
</div>

// Ensure content is above
<div className="relative z-10">
  {/* content */}
</div>
```

### Issue: Glow not showing
**Solution:** Verify blur and positioning
```tsx
// Make sure blur is applied
<div className="bg-gradient-radial from-orange-500/20 to-transparent blur-3xl"></div>

// Check if parent has overflow-hidden
<div className="overflow-hidden"> {/* This will clip blur */}
  <div className="blur-3xl"></div>
</div>

// Solution: Apply glow outside or adjust
<div className="relative">
  <div className="absolute -inset-4 blur-3xl"></div> {/* Extends beyond */}
</div>
```

### Issue: 3D effect too subtle
**Solution:** Increase shadow intensity
```css
/* Increase shadow values */
box-shadow: 
  inset 0 16px 48px rgba(0, 0, 0, 0.98),  /* Darker */
  inset 0 4px 12px rgba(0, 0, 0, 0.95),   /* Darker */
  inset 0 1px 2px rgba(255, 255, 255, 0.05); /* Brighter highlight */
```

### Issue: Performance lag
**Solution:** Reduce complexity
```tsx
// Reduce line count
{[...Array(10)].map(...)}  // Instead of 40

// Use simpler blur
className="blur-xl"  // Instead of blur-3xl

// Limit to desktop only
<div className="hidden lg:block">
  {/* Complex effects */}
</div>
```

---

## Quick Reference

### Essential Classes
```css
.glass-3d-sunken      /* Medium depth inset */
.container-3d-sunken  /* Deep inset */
.bg-gradient-radial   /* Radial gradient */
```

### Common Opacities
```tsx
opacity-10   // Very subtle
opacity-15   // Subtle
opacity-20   // Standard
opacity-25   // Visible
opacity-30   // Strong
```

### Blur Levels
```tsx
blur-sm      // 4px
blur         // 8px
blur-md      // 12px
blur-lg      // 16px
blur-xl      // 24px
blur-2xl     // 40px
blur-3xl     // 64px
blur-[100px] // Custom
```

### Line Densities
```tsx
[...Array(10)]  // Sparse
[...Array(20)]  // Medium
[...Array(30)]  // Dense
[...Array(40)]  // Very dense
```

---

## Resources

### Color Palette
- Background: `#0a0908` (near black)
- Primary: `#f97316` (orange-500)
- Text: `#f1f5f9` (slate-100)
- Muted: `rgba(255, 255, 255, 0.6)`

### Recommended Fonts
- Headings: Playfair Display (bold, italic)
- Body: Plus Jakarta Sans / Inter
- Monospace: Geist Mono

### Inspiration
- Neumorphism design
- Glassmorphism effects
- Dark mode UI patterns
- Minimal luxury aesthetics

---

## License

This design pattern is free to use in personal and commercial projects.

---

## Credits

Created for modern web applications requiring sophisticated depth effects with minimal visual noise.

**Version:** 1.0.0  
**Last Updated:** 2025
