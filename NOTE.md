## What I picked

I focused on homepage performance optimization by reducing render-blocking asset loading in the Shopify theme.

## Why it's the highest-impact thing here

Lighthouse showed performance as the weakest area, while accessibility, SEO, and best practices were already strong. During investigation I found that Swiper CSS and JavaScript assets were being loaded globally through the theme, even on pages where they were not required. This created unnecessary network requests and added render-blocking work during page load.

## What I did

I modified `layout/theme.liquid` so Swiper assets are loaded conditionally instead of globally. Assets are now loaded only on templates that require them, such as the homepage, product pages, and cart pages. I also used a non-blocking stylesheet loading approach to reduce unnecessary render delays.

I validated the change using Lighthouse in an Incognito environment to reduce extension interference.

Result:
Homepage Lighthouse performance improved from **48 → 61**, a measurable **13-point improvement**, while accessibility and SEO scores remained stable.

## What I'd do next

If I continued optimizing, I would investigate LCP-heavy images, additional JavaScript bundle optimization, and more lazy-loading opportunities for non-critical resources.