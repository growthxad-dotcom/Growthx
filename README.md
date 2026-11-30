# Telegram Landing Page (Meta Ads)

`index.html` ek static page hai. Isme `PIXEL_ID` aur `TELEGRAM_URL` badlo, phir Netlify / Vercel / Cloudflare Pages par deploy karo.

## Page ke andar ka fake-click filter
- Bot/headless browser detect hota hai (webdriver, UA, languages).
- Button tabhi chalta hai jab user ne touch/scroll/mouse kiya ho aur kam se kam 2.5 sec page par ruka ho.
- Honeypot field aur `isTrusted` check script se hue click rok dete hain.
- Meta Pixel ka `Lead` event sirf verified click par fire hota hai.

## Meta Ads Manager settings (zaroori)
1. Objective: Leads/Sales, aur optimization event `Lead` rakho. Ye "Link Click" se kaafi saaf traffic deta hai.
2. Placements: Advantage+ placements band karo. Audience Network band karo, kyunki wahan sabse zyada fake clicks aate hain. Sirf Facebook Feed, Instagram Feed, Stories aur Reels rakho.
3. Ad URL ke end me `?utm_source=meta&utm_campaign={{campaign.name}}` lagao, taaki traffic track ho.
4. Cloudflare (free) par site rakho aur Bot Fight Mode ON karo.
5. Pixel/Events Manager me Lead count aur Telegram me asli joins compare karo.
6. Bahut zyada junk IPs dikhein to Meta ka invalid-click form bharo. Ads Manager me Help > Report a problem se ye ho jata hai.

## Honest baat
100% zero fake click guarantee koi bhi nahi de sakta. Ye setup fake/bot clicks ko bahut kam kar deta hai aur Meta ko sirf asli leads par optimize karata hai.
