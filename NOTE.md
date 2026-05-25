## What I picked
I focused on homepage performance by reducing render-blocking assets.

## Why it's the highest-impact thing here
Lighthouse showed weak performance while accessibility, SEO, and best practices were already strong. Swiper assets were being loaded globally, even on pages where they were unnecessary.

## What I did
I changed theme loading behavior so Swiper CSS/JS loads conditionally instead of globally. I also used non-blocking loading patterns for CSS resources.

Performance improved from 51 → 61 (+10 points).

## What I'd do next
I would investigate LCP-heavy assets, optimize hero images, and audit additional JavaScript bundles for deferred loading opportunities.