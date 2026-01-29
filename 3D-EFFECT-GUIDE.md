# Inside 3D Effect Implementation Guide

## Overview
This implementation creates a deep, inset 3D effect on a black background with soft minimal aesthetics, inspired by the reference design.

## Key Components

### 1. CSS Utility Classes (app/globals.css)

#### `.glass-3d-sunken`
- Deep inset effect with multiple shadow layers
- Creates the appearance of elements sinking into the surface
- Used for: Cards, containers, buttons

#### `.container-3d-sunken`
- Even deeper inset effect for nested elements
- Stronger shadow intensity for maximum depth
- Used for: Input fields, inner containers, icon boxes

#### `.bg-gradient-radial`
- Radial gradient utility for center glow effects
- Creates soft lighting from within

### 2. Vertical Line Pattern
```tsx
{[...Array(20)].map((_, i) => (
  <div 
    className="absolute top-0 bottom-0 w-[1px] bg-gradient-to-b from-transparent via-white/10 to-transparent"
    style={{ left: `${(i + 1) * 5}%` }}
  />
))}
```
- Creates depth and texture
- Adjustable density (change array size)
- Adjustable opacity for subtlety

### 3. Center Glow Effect
```tsx
<div className="absolute inset-0 bg-gradient-radial from-orange-500/20 via-orange-500/5 to-transparent blur-3xl"></div>
```
- Soft spotlight from center
- Creates focal point
- Enhances 3D depth perception

### 4. Ambient Background Glow
```tsx
<div className="absolute inset-0 -z-10">
  <div className="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-[600px] h-[600px] bg-orange-500/10 rounded-full blur-[120px]"></div>
</div>
```
- Large blurred circles behind elements
- Creates atmospheric lighting
- Enhances depth and separation

## Updated Components

### Hero.tsx
- Phone mockup with deep 3D inset
- Vertical line patterns
- Center glow on map icon
- "Swipe to Discover" showcase section

### Features.tsx
- Feature cards with 3D sunken effect
- Vertical lines on hover
- Icon containers with inner glow

### HowItWorks.tsx
- Step cards with 3D effect
- Numbered badges with inset styling

### WhyDifferent.tsx
- Comparison cards with deep inset
- Vertical line patterns
- Orange accent on Glympse side

### Waitlist.tsx
- Form container with 3D effect
- Input fields with sunken appearance
- Button pills with inset styling

### ReadySection.tsx (New)
- Large showcase container
- Multi-layered 3D depth
- Center spotlight effect

## Design Principles

1. **Layered Depth**: Multiple shadow layers create realistic depth
2. **Subtle Lighting**: Soft glows guide the eye without overwhelming
3. **Minimal Color**: Black background with orange accents only
4. **Texture Through Lines**: Vertical patterns add visual interest
5. **Consistent Spacing**: Generous padding enhances the premium feel

## Customization Tips

### Adjust Depth
- Increase shadow values in CSS for deeper inset
- Add more shadow layers for complexity

### Change Line Density
- Modify array size: `[...Array(40)]` for denser lines
- Adjust spacing: `${(i + 1) * 2.5}%` for tighter spacing

### Modify Glow Intensity
- Change opacity: `from-orange-500/20` to `/30` for brighter
- Adjust blur: `blur-3xl` to `blur-[100px]` for softer

### Color Variations
- Replace `orange-500` with any color
- Maintain low opacity for subtlety
- Keep background pure black for maximum contrast

## Performance Notes

- Vertical lines use CSS only (no images)
- Blur effects are GPU-accelerated
- Minimal DOM elements for patterns
- Responsive and mobile-friendly
