---
name: scavio
description: "Scavio web data API: one key, structured JSON from 370+ platforms. Google Search, AI Mode, News, Trends, Maps, Shopping, Hotels, Flights, Play Store and Ads Transparency; ChatGPT and Gemini answers; Amazon, eBay, Walmart, Target, Home Depot, Lowe's, Costco, Sam's Club, Kroger, H-E-B, ALDI, Whole Foods Market, Dollar General, Walgreens, CVS, iHerb, Sephora, Ulta Beauty, Nordstrom, PetSmart, Petco, Chewy, Micro Center, Harbor Freight, Menards, Canadian Tire, Decathlon, Spec's, Mercado Libre, AliExpress, Etsy and TikTok Shop; Instagram, TikTok, YouTube, Twitter/X, Reddit, LinkedIn, Facebook, Threads, Pinterest, Twitch, Bluesky, Telegram, Discord, Mastodon, Truth Social, Snapchat, Tumblr, Substack, Medium, Patreon, Product Hunt, Hacker News and Stack Overflow; Douyin, Weibo, Kuaishou, Xiaohongshu, WeChat, Zhihu, Toutiao and Douban; Airbnb, Booking.com and Tripadvisor; Indeed, Glassdoor, G2, Capterra, Trustpilot and Yelp; Zillow, Redfin, Realtor.com and Rightmove; Apple App Store; SEC EDGAR, Companies House and GitHub; the Meta, TikTok and LinkedIn ad libraries; URL to Markdown, website crawling and website screenshots. Routes each request to the platform reference, quotes the credit cost before a paid call, and handles 402 and 429. Use when the user wants public data from any of these sites, code that calls Scavio, or a cost estimate."
version: 1.1.0
tags: scavio, web-data-api, scraper-api, serp-api, social-media-api, ecommerce-api, google-search, amazon, instagram, tiktok, youtube, linkedin, reddit, structured-data, json, ai-agents, langchain, crewai, autogen
metadata:
  openclaw:
    requires:
      env:
        - SCAVIO_API_KEY
    primaryEnv: SCAVIO_API_KEY
    timeout: 120
    throttle: 1
    emoji: "\U0001F310"
    homepage: https://scavio.dev/docs?utm_source=agent-skills&utm_medium=skill&utm_campaign=scavio
---

# Scavio - One API Key for 370+ Web Data Platforms

Scavio returns public pages from 370+ platforms as structured JSON through one API key. This file is the router. It says which platform reference to read, how every request is shaped, what a call costs, and what to do when one fails. The files under `references/` hold the endpoints, parameters, measured response shapes and the traps for each platform. Open the reference before the first call to a platform in a session, and call from the reference, not from memory.

## When to trigger

Use this skill when the user asks to:
- Pull public data from any platform in the table below: profiles, posts, comments, products, prices, reviews, listings, jobs, salaries, filings, ads, search results, transcripts
- Write code that calls the Scavio API in any language
- Estimate what a data job will cost in credits, or check their balance
- Turn an arbitrary URL into Markdown or a screenshot, or crawl a whole site, its sitemap or a URL list to Markdown

Do not use it for a site that is not in the table. For an arbitrary page, `references/url-to-markdown-api.md` and `references/website-screenshot-api.md` are the fallbacks; for many pages of any site, `references/website-crawler-api.md`.

## Platforms

Each row is one reference file. Open it before the first call to that platform. Endpoint counts and credits are per call unless the row says otherwise; the reference has the exact table. A price in brackets with a date replaces the first one on that date (00:00 UTC).

**Search**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| ChatGPT | [chatgpt-scraper-api](references/chatgpt-scraper-api.md) | 1 | 2 |
| Gemini | [gemini-scraper-api](references/gemini-scraper-api.md) | 1 | 5 |
| Google AI Mode | [google-ai-mode-api](references/google-ai-mode-api.md) | 1 | 1 |
| Google Maps | [google-maps-api](references/google-maps-api.md) | 4 | 1; geo-grid bills per point |
| Google News | [google-news-api](references/google-news-api.md) | 1 | 1 |
| Google Search | [google-search-api](references/google-search-api.md) | 2 | 1 |
| Google Trends | [google-trends-api](references/google-trends-api.md) | 2 | 1 |
| Similarweb (similarweb.com: website traffic estimates; any public domain) | [similarweb-traffic-api](references/similarweb-traffic-api.md) | 1 | 2 |

**Commerce**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| 1688.com | [1688-api](references/1688-api.md) | 3 | 1 |
| Abercrombie & Fitch | [abercrombie-hollister-api](references/abercrombie-hollister-api.md) | 10 | 1; reviews without url 2 |
| Academy Sports + Outdoors | [academy-sports-api](references/academy-sports-api.md) | 9 | 1 |
| Ace Hardware | [ace-hardware-prices-api](references/ace-hardware-prices-api.md) | 11 | 1; search and product 2, store-stock 1 per 5 stores (nearby 6) |
| Action | [action-com-api](references/action-com-api.md) | 16 | 1 |
| adidas | [adidas-api](references/adidas-api.md) | 8 | 2 |
| Adorama (cameras, lenses, audio, used gear) | [adorama-api](references/adorama-api.md) | 3 | 1 |
| Albert Heijn | [albert-heijn-bonus-prices-api](references/albert-heijn-bonus-prices-api.md) | 8 | 1 |
| Albertsons (Safeway, Vons, Jewel-Osco) | [safeway-grocery-data](references/safeway-grocery-data.md) | 6 | 1 |
| ALDI | [aldi-grocery-data](references/aldi-grocery-data.md) | 3 | 1 |
| Alibaba.com | [alibaba-wholesale-api](references/alibaba-wholesale-api.md) | 11 | 1 |
| AliExpress | [aliexpress-product-data](references/aliexpress-product-data.md) | 6 | 1 (1 or 2 from January 31, 2027) |
| Allegro | [allegro-api](references/allegro-api.md) | 7 | 2 |
| Amazon | [amazon-product-data](references/amazon-product-data.md) | 3 | 1 |
| American Eagle & Aerie (jeans, clothing, intimates, activewear) | [american-eagle-api](references/american-eagle-api.md) | 3 | 1 |
| Ankorstore | [ankorstore-api](references/ankorstore-api.md) | 5 | search and category 5; product, brand and categories 1 |
| ANTOnline (antonline.com: graphics cards, computers, monitors, consoles, networking; US, USD) | [antonline-api](references/antonline-api.md) | 2 | 1 |
| Argos | [argos-stock-checker-api](references/argos-stock-checker-api.md) | 10 | 2 |
| Asda | [asda-grocery-prices-api](references/asda-grocery-prices-api.md) | 8 | 1 |
| Ashley Furniture | [ashley-furniture-api](references/ashley-furniture-api.md) | 6 | 2; search and product 1 on ca, ph, sa and tr |
| ASICS (UK + EU) | [asics-running-shoes-api](references/asics-running-shoes-api.md) | 4 | 2 |
| ASOS | [asos-api](references/asos-api.md) | 11 | 1 |
| ASUS Store (laptops, monitors, desktops, handhelds, components; us, ca, gb, au, de) | [asus-store-api](references/asus-store-api.md) | 2 | 1 |
| Atacadao | [atacadao-api](references/atacadao-api.md) | 10 | 1 |
| Autotrader | [autotrader-api](references/autotrader-api.md) | 5 | 2 |
| AutoZone | [autozone-api](references/autozone-api.md) | 12 | 1; br search, product and store-stock 2 |
| B&H Photo (cameras, lenses, audio) | [bh-photo-api](references/bh-photo-api.md) | 2 | 2 |
| B-Stock | [b-stock-api](references/b-stock-api.md) | 4 | 1 |
| Barnes & Noble | [barnes-and-noble-api](references/barnes-and-noble-api.md) | 10 | 1 |
| Bath & Body Works | [bath-and-body-works-api](references/bath-and-body-works-api.md) | 10 | 1 |
| Bed Bath & Beyond | [bed-bath-and-beyond-api](references/bed-bath-and-beyond-api.md) | 9 | 1; search, category and deal lists 2 |
| Belk | [belk-api](references/belk-api.md) | 10 | 2; product and variant 2 or 4, store availability 1 plus 2 per variant looked up |
| Best Buy | [best-buy-product-data](references/best-buy-product-data.md) | 10 | US 2 (stores and suggestions 1, deals and pcmcat pages 3); Canada 1 |
| Big W | [big-w-stock-checker-api](references/big-w-stock-checker-api.md) | 10 | 1; product 2, store-stock 2-3 |
| BJ's Wholesale Club | [bjs-wholesale-club-api](references/bjs-wholesale-club-api.md) | 7 | 1 |
| Blain's Farm & Fleet | [blains-farm-and-fleet-api](references/blains-farm-and-fleet-api.md) | 6 | 2 |
| bol.com | [bol-com-api](references/bol-com-api.md) | 9 | 2; product by EAN 4 |
| Bonanza | [bonanza-marketplace-api](references/bonanza-marketplace-api.md) | 10 | 1; listing with description 2; booth with profile 2 |
| Books-A-Million | [books-a-million-api](references/books-a-million-api.md) | 7 | 1 |
| Boot Barn | [boot-barn-api](references/boot-barn-api.md) | 6 | 2 |
| Boots | [boots-uk-api](references/boots-uk-api.md) | 4 | 1 (2 when answered on the second attempt) |
| Bose | [bose-api](references/bose-api.md) | 3 | 2 |
| Bring a Trailer | [bring-a-trailer-api](references/bring-a-trailer-api.md) | 8 | 1 |
| Brother USA Store (brother-usa.com: printers, ink and toner, label makers, sewing and crafting machines, refurbished; US, USD) | [brother-store-api](references/brother-store-api.md) | 2 | 1 |
| Build-A-Bear | [build-a-bear-api](references/build-a-bear-api.md) | 7 | 1 |
| Bunnings Warehouse | [bunnings-stock-checker-api](references/bunnings-stock-checker-api.md) | 11 | 1; stock 1 per store |
| Buscape + Zoom | [buscape-zoom-api](references/buscape-zoom-api.md) | 12 | 1 |
| C&A Brasil | [cea-brasil-api](references/cea-brasil-api.md) | 11 | 1 |
| Canada Computers (canadacomputers.com: PC components, graphics cards, laptops, monitors; Canada, en / fr) | [canada-computers-api](references/canada-computers-api.md) | 3 | 1 |
| Canadian Tire | [canadian-tire-api](references/canadian-tire-api.md) | 6 | 1 |
| CanaKit (canakit.com: Raspberry Pi kits and boards, Arduino, electronic kits and parts; USD, product also CAD) | [canakit-api](references/canakit-api.md) | 2 | 1 |
| Canon USA Store (usa.canon.com: cameras, lenses, printers, ink and paper, scanners, refurbished; US, USD) | [canon-store-api](references/canon-store-api.md) | 2 | 1 |
| CarGurus | [cargurus-api](references/cargurus-api.md) | 8 | 1 |
| CarMax | [carmax-api](references/carmax-api.md) | 12 | 1 |
| Carrefour | [carrefour-api](references/carrefour-api.md) | 9 | 1; Belgium search and product 2 |
| Carrefour Brasil | [carrefour-brasil-api](references/carrefour-brasil-api.md) | 9 | 1 |
| Cars.com | [cars-com-api](references/cars-com-api.md) | 8 | 1 |
| Carvana | [carvana-api](references/carvana-api.md) | 6 | 1 |
| Casas Bahia | [casas-bahia-api](references/casas-bahia-api.md) | 4 | 2 |
| Cdiscount | [cdiscount-prices-api](references/cdiscount-prices-api.md) | 5 | 2; offers 5 |
| Centauro | [centauro-api](references/centauro-api.md) | 7 | 1 |
| Chewy | [chewy-product-data](references/chewy-product-data.md) | 2 | 10 |
| Coach and Kate Spade Outlet | [coach-api](references/coach-api.md) | 9 | 1; Kate Spade Outlet 2 |
| Cobasi | [cobasi-api](references/cobasi-api.md) | 11 | 1 |
| Coles | [coles-grocery-prices-api](references/coles-grocery-prices-api.md) | 8 | 1 |
| Columbia Sportswear | [columbia-sportswear-api](references/columbia-sportswear-api.md) | 3 | 2 |
| Corsair (keyboards, mice, headsets, PC components; us, ca, gb, de, fr, es, it, pl, se, jp) | [corsair-api](references/corsair-api.md) | 3 | 1 |
| Costco | [costco-product-data](references/costco-product-data.md) | 13 | 1; US search, category, deals and clearance 2; multi-warehouse prices, stock and gas scale with warehouse count |
| Costway (costway.com + costway.ca: online home, furniture, appliance, outdoor and baby store; us in USD, ca in CAD) | [costway-api](references/costway-api.md) | 2 | 1 |
| Crocs | [crocs-api](references/crocs-api.md) | 3 | 1 |
| Cult Beauty | [cult-beauty-api](references/cult-beauty-api.md) | 7 | 1 |
| Currys | [currys-prices-api](references/currys-prices-api.md) | 7 | 1; search 2 |
| Curtsy | [curtsy-api](references/curtsy-api.md) | 12 | 1; product with comments 2 |
| CVS | [cvs-product-data](references/cvs-product-data.md) | 3 | 1; product 2 |
| Dafiti | [dafiti-api](references/dafiti-api.md) | 7 | 1 |
| Darty | [darty-store-stock-api](references/darty-store-stock-api.md) | 11 | 1; offers 2 |
| Decathlon | [decathlon-product-data](references/decathlon-product-data.md) | 2 | 2 |
| Dell (laptops, desktops, monitors, accessories; us, ca, gb, de, fr, au, jp) | [dell-api](references/dell-api.md) | 3 | 1 |
| Depop | [depop-api](references/depop-api.md) | 14 | 1; product 2 outside the US; nz 5, product 6 |
| Dermstore | [dermstore-skincare-prices-api](references/dermstore-skincare-prices-api.md) | 7 | 1 |
| DHgate (dhgate.com: the cross-border wholesale and retail marketplace; English site, USD for 192 ship-to countries) | [dhgate-api](references/dhgate-api.md) | 3 | 1 |
| Dick's Sporting Goods | [dicks-sporting-goods-api](references/dicks-sporting-goods-api.md) | 9 | 1; product, reviews 2 |
| DigiKey | [digikey-api](references/digikey-api.md) | 3 | 2; product by DigiKey part number 4 |
| Discogs | [discogs-api](references/discogs-api.md) | 10 | 1 |
| Discount Tire | [discount-tire-prices-api](references/discount-tire-prices-api.md) | 15 | 1 |
| Disney Store | [disney-store-api](references/disney-store-api.md) | 7 | 1 |
| Dollar General | [dollar-general-api](references/dollar-general-api.md) | 5 | 1 |
| Dollar Tree | [dollar-tree-bulk-prices-api](references/dollar-tree-bulk-prices-api.md) | 10 | 1; stores 5 |
| DoorDash | [doordash-api](references/doordash-api.md) | 2 | 2 |
| Douglas | [douglas-beauty-api](references/douglas-beauty-api.md) | 10 | 1 (Italy 2); variant EANs +1 each |
| Drogasil + Droga Raia | [drogasil-droga-raia-api](references/drogasil-droga-raia-api.md) | 11 | 1 |
| Dyson (vacuums, hair care, air purifiers, spare parts) | [dyson-api](references/dyson-api.md) | 2 | 1 |
| eBay | [ebay-product-data](references/ebay-product-data.md) | 3 | 1; sold 3 per 20 |
| eBid | [ebid-auction-api](references/ebid-auction-api.md) | 10 | 1 |
| Edmunds | [edmunds-api](references/edmunds-api.md) | 8 | 2 |
| El Corte Ingles | [el-corte-ingles-api](references/el-corte-ingles-api.md) | 10 | 1 |
| Enjoei | [enjoei-api](references/enjoei-api.md) | 9 | 1 |
| Entertainment Earth | [entertainment-earth-api](references/entertainment-earth-api.md) | 7 | 1 |
| Estante Virtual | [estante-virtual-api](references/estante-virtual-api.md) | 12 | 1; copies with sellers ceil((1 + copies) / 5) |
| EstateSales.net | [estate-sales-net-api](references/estate-sales-net-api.md) | 6 | 1 |
| Etsy | [etsy-product-data](references/etsy-product-data.md) | 5 | 2 |
| Family Dollar | [family-dollar-api](references/family-dollar-api.md) | 11 | 1 |
| Fanatics | [fanatics-merchandise-api](references/fanatics-merchandise-api.md) | 5 | 1 |
| Fashion Nova | [fashion-nova-api](references/fashion-nova-api.md) | 7 | 1 |
| Ferguson | [ferguson-api](references/ferguson-api.md) | 3 | search and category 2; product 4 (2 when no price shown) |
| Five Below | [five-below-store-stock-api](references/five-below-store-stock-api.md) | 8 | 1 |
| Fnac | [fnac-api](references/fnac-api.md) | 9 | 1; reviews 2 |
| Foot Locker | [foot-locker-api](references/foot-locker-api.md) | 10 | 1 |
| Gap Inc. | [gap-old-navy-api](references/gap-old-navy-api.md) | 11 | 1 |
| Global Industrial | [global-industrial-api](references/global-industrial-api.md) | 5 | 1 |
| GOAT | [goat-sneaker-prices-api](references/goat-sneaker-prices-api.md) | 8 | 1; product 2, countries 0 |
| Google Shopping | [google-shopping-api](references/google-shopping-api.md) | 3 | 1 |
| Grailed | [grailed-api](references/grailed-api.md) | 10 | 1; search pages 6-25 2-5, seller listings by seller id 2 |
| H&M | [hm-api](references/hm-api.md) | 9 | 1; product 2 |
| Hallmark | [hallmark-ornaments-api](references/hallmark-ornaments-api.md) | 8 | 1 |
| Harbor Freight | [harbor-freight-api](references/harbor-freight-api.md) | 7 | 1 |
| Harley-Davidson | [harley-davidson-api](references/harley-davidson-api.md) | 3 | 1 |
| HEB | [heb-grocery-data](references/heb-grocery-data.md) | 3 | 2 |
| HEMA | [hema-store-stock-api](references/hema-store-stock-api.md) | 13 | 1 (1 or 3 from January 31, 2027) |
| Hershey's Store | [hersheys-candy-prices-api](references/hersheys-candy-prices-api.md) | 5 | 1 |
| HMV (hmv.com: UK music, film and pop-culture retailer; gb in GBP) | [hmv-api](references/hmv-api.md) | 3 | 1 |
| Home Depot | [home-depot-product-data](references/home-depot-product-data.md) | 12 | US 2 (shipping 4); Canada 1 |
| Hot Topic + BoxLunch | [hot-topic-api](references/hot-topic-api.md) | 8 | 1 |
| HP Store (hp.com/us-en/shop: laptops, desktops, printers, ink and toner, monitors, accessories; US, USD) | [hp-store-api](references/hp-store-api.md) | 2 | 1 |
| iHerb | [iherb-product-data](references/iherb-product-data.md) | 4 | 2 |
| IKEA | [ikea-api](references/ikea-api.md) | 12 | 1; compare 1 per market |
| ILVA (Denmark + Sweden) | [ilva-api](references/ilva-api.md) | 1 | 1 |
| Instacart | [instacart-api](references/instacart-api.md) | 11 | 1; search 3, cross-search 3-4 |
| JB Hi-Fi | [jb-hi-fi-prices-api](references/jb-hi-fi-prices-api.md) | 11 | 1; store-stock by postcode and reviews by SKU 2 |
| JCPenney | [jcpenney-product-data](references/jcpenney-product-data.md) | 11 | 1 |
| Jellycat (soft toys and plush: Bashful bunnies, Amuseables, baby, books, gifts) | [jellycat-api](references/jellycat-api.md) | 6 | 1 |
| Journeys | [journeys-shoes-api](references/journeys-shoes-api.md) | 9 | 1 |
| Jumbo Supermarkten | [jumbo-supermarket-prices-api](references/jumbo-supermarket-prices-api.md) | 8 | 1 |
| KaBuM! | [kabum-api](references/kabum-api.md) | 7 | 1 |
| Kelley Blue Book | [kelley-blue-book-api](references/kelley-blue-book-api.md) | 8 | 1 (car value at a chosen ZIP 2 or 6; deep reviews 1 or 5) |
| Kleinanzeigen (kleinanzeigen.de: Germany's classifieds marketplace; de in EUR) | [kleinanzeigen-api](references/kleinanzeigen-api.md) | 4 | 1 |
| Kohl's | [kohls-product-data](references/kohls-product-data.md) | 9 | 2; stores 1 |
| Kroger | [kroger-grocery-data](references/kroger-grocery-data.md) | 8 | 1; search and product 2, store prices 3; Smith's and King Soopers 2 or 4 |
| L.L.Bean | [llbean-api](references/llbean-api.md) | 11 | 1 |
| Lands' End | [lands-end-api](references/lands-end-api.md) | 3 | 1 |
| Lenovo (laptops, desktops, tablets, displays, accessories) | [lenovo-api](references/lenovo-api.md) | 3 | 1 |
| Leroy Merlin | [leroy-merlin-api](references/leroy-merlin-api.md) | 13 | 1 in br; it 1-2, ro 1, es/pt/pl 2, fr 5 |
| LG (lg.com US shop: TVs, appliances, monitors, laptops) | [lg-com-api](references/lg-com-api.md) | 3 | 1 |
| Liquidation.com | [liquidation-com-api](references/liquidation-com-api.md) | 4 | 1 |
| Lojas Renner | [lojas-renner-api](references/lojas-renner-api.md) | 7 | 1 |
| London Drugs (londondrugs.com: the Canadian retail and drugstore chain; Canada only, CAD) | [london-drugs-api](references/london-drugs-api.md) | 4 | 1 |
| Lookfantastic | [lookfantastic-api](references/lookfantastic-api.md) | 7 | 1 |
| Louis Vuitton | [louis-vuitton-api](references/louis-vuitton-api.md) | 4 | 2 |
| Lowe's | [lowes-product-data](references/lowes-product-data.md) | 4 | 2; reviews 1 |
| lululemon (yoga and running clothing, leggings, shoes, bags) | [lululemon-api](references/lululemon-api.md) | 4 | 1 |
| Macy's | [macys-product-data](references/macys-product-data.md) | 9 | 1 |
| Magalu (Magazine Luiza) | [magalu-magazine-luiza-api](references/magalu-magazine-luiza-api.md) | 8 | 2 |
| Maisons du Monde | [maisons-du-monde-api](references/maisons-du-monde-api.md) | 9 | 1 |
| Mark's | [marks-api](references/marks-api.md) | 8 | 1 |
| Marktplaats | [marktplaats-api](references/marktplaats-api.md) | 8 | 1; seller-listings page 2+ up to 2 |
| McMaster-Carr | [mcmaster-carr-api](references/mcmaster-carr-api.md) | 3 | 1 |
| Media Expert | [media-expert-api](references/media-expert-api.md) | 13 | 1; store-stock and categories 2, sorted or lazy lists 3 |
| MediaMarkt | [mediamarkt-api](references/mediamarkt-api.md) | 8 | 1; Spain 2 |
| Meijer | [meijer-api](references/meijer-api.md) | 10 | 1 |
| Menards | [menards-product-data](references/menards-product-data.md) | 3 | search 2; product 1, 2 with store_id; stores 1 |
| Mercado Libre | [mercadolibre-product-data](references/mercadolibre-product-data.md) | 5 | 2; reviews 1 |
| Mercari | [mercari-api](references/mercari-api.md) | 11 | 1 |
| Mercato | [mercato-grocery-api](references/mercato-grocery-api.md) | 11 | 1 |
| METRO / Makro | [metro-makro-api](references/metro-makro-api.md) | 8 | 1 |
| Michael Kors (handbags, watches, shoes, clothing, outlet) | [michael-kors-api](references/michael-kors-api.md) | 3 | 1 |
| Michaels | [michaels-craft-prices-api](references/michaels-craft-prices-api.md) | 11 | 2; category or deals with a /shop/ link or path 4 |
| Micro Center | [micro-center-api](references/micro-center-api.md) | 3 | 2; stores 1 |
| Microsoft Store (Surface, Xbox hardware) | [microsoft-store-api](references/microsoft-store-api.md) | 3 | 1 |
| Mouser Electronics | [mouser-api](references/mouser-api.md) | 4 | 2 |
| MSC Industrial Supply | [msc-industrial-api](references/msc-industrial-api.md) | 5 | 5 |
| MSI Store (laptops, desktops, monitors, graphics cards, components) | [msi-store-api](references/msi-store-api.md) | 6 | 1 |
| Natura | [natura-api](references/natura-api.md) | 7 | 1 |
| Neiman Marcus | [neiman-marcus-api](references/neiman-marcus-api.md) | 3 | 1; product 2 |
| Nellis Auction | [nellis-auction-api](references/nellis-auction-api.md) | 4 | 1 |
| Netshoes | [netshoes-api](references/netshoes-api.md) | 11 | 1 |
| Newegg | [newegg-api](references/newegg-api.md) | 10 | 2 |
| Nike | [nike-api](references/nike-api.md) | 8 | 1 |
| Nordstrom | [nordstrom-product-data](references/nordstrom-product-data.md) | 8 | 5; availability and reviews 10 |
| Nordstrom Rack | [nordstrom-rack-product-data](references/nordstrom-rack-product-data.md) | 8 | 5; availability and reviews 10 |
| Notino | [notino-api](references/notino-api.md) | 10 | 1 (gb 2); paged, sorted or filtered category, brand, promo 3 (gb 4) |
| O Boticario + Eudora | [boticario-eudora-api](references/boticario-eudora-api.md) | 11 | 1; page endpoints 1-2, prices 1 per 5 SKUs |
| O'Reilly Auto Parts | [oreilly-auto-parts-api](references/oreilly-auto-parts-api.md) | 14 | 2; product by part number, ZIP lookups, brand index and deals 4, cross-reference 2-6 |
| OfferUp | [offerup-api](references/offerup-api.md) | 5 | 1; listing 2 when it needs a second fetch |
| Office Depot | [office-depot-product-data](references/office-depot-product-data.md) | 6 | 1 |
| OLX | [olx-api](references/olx-api.md) | 9 | 1 |
| On | [on-running-shoes-api](references/on-running-shoes-api.md) | 4 | 1 |
| OnBuy (onbuy.com: UK online marketplace of business sellers; gb in GBP, ie in EUR) | [onbuy-api](references/onbuy-api.md) | 4 | 1 |
| OTTO | [otto-de-api](references/otto-de-api.md) | 9 | 1; product 2 |
| Overclockers UK (graphics cards, PC components, gaming PCs) | [overclockers-uk-api](references/overclockers-uk-api.md) | 5 | 1 |
| Overstock (overstock.com: online furniture, rugs and home store; us in USD) | [overstock-api](references/overstock-api.md) | 2 | 1 |
| PacSun | [pacsun-api](references/pacsun-api.md) | 9 | 1 |
| Pandora (us.pandora.net: the jewelry store, not the music service) | [pandora-jewelry-api](references/pandora-jewelry-api.md) | 3 | 1 |
| Party City | [party-city-api](references/party-city-api.md) | 9 | 1 |
| PC Express (Superstore, No Frills, Loblaws, Maxi) | [loblaws-grocery-prices-api](references/loblaws-grocery-prices-api.md) | 7 | 1; product 5 (1 from the search listing), store 5 |
| PcComponentes | [pccomponentes-prices-api](references/pccomponentes-prices-api.md) | 8 | 1 |
| Petco | [petco-product-data](references/petco-product-data.md) | 5 | 1 |
| PetSmart | [petsmart-product-data](references/petsmart-product-data.md) | 6 | 1 |
| Petz | [petz-api](references/petz-api.md) | 7 | 1 |
| Pichau | [pichau-api](references/pichau-api.md) | 11 | 1 |
| PiShop (pishop.us + pishop.ca: Raspberry Pi boards, kits, accessories; US USD, Canada CAD) | [pishop-api](references/pishop-api.md) | 3 | 1 |
| PlayStation Direct (PS5 hardware, games) | [playstation-direct-api](references/playstation-direct-api.md) | 2 | 1 |
| Pokémon Center | [pokemon-center-api](references/pokemon-center-api.md) | 4 | 1; category 2 on us |
| Poshmark | [poshmark-api](references/poshmark-api.md) | 15 | 1 |
| Publix | [publix-api](references/publix-api.md) | 11 | 1 |
| Quill | [quill-office-supplies-api](references/quill-office-supplies-api.md) | 6 | 1 |
| QVC + HSN | [qvc-hsn-api](references/qvc-hsn-api.md) | 10 | 1 |
| Rack Room Shoes | [rack-room-shoes-api](references/rack-room-shoes-api.md) | 8 | 1; store stock by ZIP ceil((stores checked + 1) / 5) |
| Rakuten | [rakuten-cashback-api](references/rakuten-cashback-api.md) | 9 | 1 |
| Ralph Lauren | [ralph-lauren-api](references/ralph-lauren-api.md) | 3 | 2 |
| Razer Store (razer.com: gaming mice, keyboards, headsets, laptops, chairs, accessories; us, ca, gb, eu, au, sg, ap, hk) | [razer-store-api](references/razer-store-api.md) | 1 | 1 |
| REI | [rei-api](references/rei-api.md) | 9 | 2 |
| Reverb | [reverb-price-guide-api](references/reverb-price-guide-api.md) | 15 | 1; listing, shop, seller feedback 2; product reviews by slug 2 |
| Revolve (designer clothing, dresses, shoes) | [revolve-api](references/revolve-api.md) | 3 | 2 |
| Riachuelo | [riachuelo-api](references/riachuelo-api.md) | 4 | 1 |
| RockAuto | [rockauto-parts-api](references/rockauto-parts-api.md) | 11 | 1 |
| RONA | [rona-api](references/rona-api.md) | 9 | prices, categories, stores, store 1; search, deals 2-3; category 1-3; product, stock 3 |
| RS Components | [rs-components-api](references/rs-components-api.md) | 4 | 2 |
| Sainsbury's | [sainsburys-grocery-prices-api](references/sainsburys-grocery-prices-api.md) | 9 | 1 |
| Saks Fifth Avenue | [saks-fifth-avenue-api](references/saks-fifth-avenue-api.md) | 9 | 2 |
| Sally Beauty | [sally-beauty-api](references/sally-beauty-api.md) | 9 | 1 |
| Sam's Club | [sams-club-product-data](references/sams-club-product-data.md) | 6 | 2; clubs 1 |
| Samsung US Store (samsung.com/us: phones, tablets, watches, TVs, monitors, appliances, storage; US, USD) | [samsung-store-api](references/samsung-store-api.md) | 1 | 1 |
| Scan Computers (scan.co.uk: graphics cards, PC components, gaming PCs) | [scan-co-uk-api](references/scan-co-uk-api.md) | 4 | 1 |
| Scheels | [scheels-api](references/scheels-api.md) | 8 | 1 |
| Sephora | [sephora-product-data](references/sephora-product-data.md) | 9 | US 1 (product 2); Canada 1 (product and offers 2) |
| SharkNinja | [sharkninja-api](references/sharkninja-api.md) | 6 | 1 |
| Shopee | [shopee-api](references/shopee-api.md) | 8 | 1 to 20 |
| Shopify stores | [shopify-store-api](references/shopify-store-api.md) | 8 | 1 |
| Shoppers Drug Mart (shoppersdrugmart.ca: the Canadian retail and drugstore chain; Canada only, CAD) | [shoppers-drug-mart-api](references/shoppers-drug-mart-api.md) | 3 | 2 |
| Skate Warehouse | [skate-warehouse-api](references/skate-warehouse-api.md) | 6 | 1 |
| Skechers | [skechers-api](references/skechers-api.md) | 3 | 1 |
| Space NK | [space-nk-api](references/space-nk-api.md) | 9 | 1; search, category, brand with full=true up to 5 |
| SparkFun (sparkfun.com: development boards, sensors, GNSS / RTK, kits, parts; US, USD) | [sparkfun-api](references/sparkfun-api.md) | 3 | 1 |
| Spec's | [specs-liquor-prices](references/specs-liquor-prices.md) | 3 | 5 |
| Spirit Halloween + Spencer's | [spirit-halloween-spencers-api](references/spirit-halloween-spencers-api.md) | 8 | 1 |
| SportChek | [sportchek-api](references/sportchek-api.md) | 8 | 1 |
| Sportsman's Warehouse | [sportsmans-warehouse-api](references/sportsmans-warehouse-api.md) | 5 | 1 |
| SSENSE | [ssense-api](references/ssense-api.md) | 7 | 1 |
| Staples | [staples-ink-prices-api](references/staples-ink-prices-api.md) | 12 | 1 |
| StockX | [stockx-market-data-api](references/stockx-market-data-api.md) | 6 | 2; market 4 by url key |
| Stone Island | [stone-island-api](references/stone-island-api.md) | 6 | 1 |
| Subito.it | [subito-it-api](references/subito-it-api.md) | 4 | 1 |
| SupplyHouse.com | [supplyhouse-api](references/supplyhouse-api.md) | 7 | 1 |
| Supreme | [supreme-clothing-api](references/supreme-clothing-api.md) | 3 | 1 |
| Sweetwater | [sweetwater-api](references/sweetwater-api.md) | 6 | 1 |
| T.J. Maxx | [tj-maxx-api](references/tj-maxx-api.md) | 7 | 1 |
| TackleDirect | [tackledirect-fishing-tackle-prices](references/tackledirect-fishing-tackle-prices.md) | 5 | 1 |
| Talabat | [talabat-api](references/talabat-api.md) | 3 | 1 |
| Target | [target-product-data](references/target-product-data.md) | 5 | 1 |
| TaylorMade | [taylormade-api](references/taylormade-api.md) | 5 | 1 |
| TCGplayer | [tcgplayer-api](references/tcgplayer-api.md) | 13 | 1 |
| Temu | [temu-api](references/temu-api.md) | 2 | 5 or 8 |
| Terabyteshop | [terabyte-api](references/terabyte-api.md) | 9 | 1 |
| Tesco | [tesco-grocery-prices-api](references/tesco-grocery-prices-api.md) | 7 | gb 2, ie 1 |
| The Works (theworks.co.uk: UK books, toys, games, jigsaws, stationery and crafts store; gb in GBP) | [the-works-uk-api](references/the-works-uk-api.md) | 4 | 1 |
| thredUP | [thredup-api](references/thredup-api.md) | 12 | 1 |
| ThriftBooks | [thriftbooks-api](references/thriftbooks-api.md) | 8 | 1 |
| TikTok Shop | [tiktok-shop-api](references/tiktok-shop-api.md) | 8 | 1 (1 or 2 from January 31, 2027) |
| Titleist | [titleist-api](references/titleist-api.md) | 6 | 1 |
| Tractor Supply | [tractor-supply-prices-api](references/tractor-supply-prices-api.md) | 12 | 1; product 2 on a store's first lookup, store-prices 1 per 5 lookups (25 new stores 11) |
| Trade Me (trademe.co.nz: New Zealand's online marketplace; New Zealand only, NZD) | [trade-me-api](references/trade-me-api.md) | 2 | 1 |
| Tradera (tradera.com: Sweden's online marketplace for auctions, fixed-price and second-hand items; se in SEK) | [tradera-api](references/tradera-api.md) | 3 | 1 |
| Trendyol | [trendyol-api](references/trendyol-api.md) | 12 | 1 |
| TrueCar | [truecar-api](references/truecar-api.md) | 9 | 1 |
| Uber Eats | [uber-eats-api](references/uber-eats-api.md) | 2 | 1 |
| Ubiquiti Store (store.ui.com: UniFi Wi-Fi, switching, cloud gateways, cameras, door access; us, ca, uk, eu, jp, br, mx, sg, tw, me) | [ubiquiti-store-api](references/ubiquiti-store-api.md) | 3 | 1; whole-store search 2 |
| UGG (boots, slippers, sandals, shoes, clothing) | [ugg-api](references/ugg-api.md) | 3 | 2 |
| Ulta Beauty | [ulta-beauty-api](references/ulta-beauty-api.md) | 4 | 1 |
| Under Armour | [under-armour-api](references/under-armour-api.md) | 5 | 1 |
| Uniqlo | [uniqlo-api](references/uniqlo-api.md) | 12 | 1; store stock by product 2; prices 1 per market |
| Veepee marketplace | [veepee-api](references/veepee-api.md) | 4 | 1 |
| Verizon (verizon.com online device shop: smartphones, smartwatches, tablets, hotspots, accessories; US, USD) | [verizon-api](references/verizon-api.md) | 2 | 1 |
| Vestiaire Collective | [vestiaire-collective-api](references/vestiaire-collective-api.md) | 10 | 1; category by path 2 |
| Vevor | [vevor-api](references/vevor-api.md) | 11 | 1; prices 3 |
| Victoria's Secret and PINK | [victorias-secret-api](references/victorias-secret-api.md) | 5 | 1 |
| vidaXL (vidaxl.co.uk: online home, garden and furniture store; gb in GBP, ie in EUR, au in AUD, ae in AED) | [vidaxl-api](references/vidaxl-api.md) | 3 | 1 |
| Vinted | [vinted-api](references/vinted-api.md) | 9 | 1 |
| Walgreens | [walgreens-product-data](references/walgreens-product-data.md) | 4 | 2; stock 4 |
| Wallapop | [wallapop-api](references/wallapop-api.md) | 5 | 1 |
| Walmart | [walmart-product-data](references/walmart-product-data.md) | 8 | 1; 2 for walmart.com.mx search/category or store-targeted search/product |
| Waterstones (waterstones.com: UK bookseller, books, signed and exclusive editions and its bookshops; gb in GBP) | [waterstones-api](references/waterstones-api.md) | 5 | 1 |
| Wayfair | [wayfair-api](references/wayfair-api.md) | 4 | 1 |
| Whatnot | [whatnot-api](references/whatnot-api.md) | 10 | 1; search and listing outside the US 2 |
| Whole Foods Market | [whole-foods-grocery-data](references/whole-foods-grocery-data.md) | 7 | 1 |
| Williams-Sonoma | [williams-sonoma-api](references/williams-sonoma-api.md) | 12 | 1; search and category 5 |
| Woolworths Australia | [woolworths-grocery-prices-api](references/woolworths-grocery-prices-api.md) | 10 | 1; category and specials 2, store-stock 2 (3 with a postcode) |
| Woot (daily deals: electronics, home, tools, sports, grocery, clearance) | [woot-deals-api](references/woot-deals-api.md) | 5 | 1 |
| World Market | [world-market-api](references/world-market-api.md) | 3 | 1 |
| YesStyle | [yesstyle-api](references/yesstyle-api.md) | 9 | search, category, brand, deals, product 2; product with variants 3; reviews, suggestions, brands, markets 1 |
| YETI | [yeti-api](references/yeti-api.md) | 7 | 1 |
| Zappos | [zappos-api](references/zappos-api.md) | 7 | 1 |
| Zara | [zara-api](references/zara-api.md) | 12 | 2; some 4 or 6; cn 1 |
| Zoro | [zoro-api](references/zoro-api.md) | 6 | 1 |

**Social and video**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Behance | [behance-api](references/behance-api.md) | 1 | 1 (2 from January 31, 2027) |
| Bluesky | [bluesky-api](references/bluesky-api.md) | 6 | 1 (2 or 3 from January 31, 2027) |
| DeviantArt | [deviantart-api](references/deviantart-api.md) | 5 | 1 or 2 (2 or 4 from January 31, 2027) |
| Discord | [discord-server-api](references/discord-server-api.md) | 3 | 1 or 3 (1, 2 or 5 from January 31, 2027) |
| Discourse | [discourse-forum-api](references/discourse-forum-api.md) | 3 | 3, 6 or 7 (5, 13 or 14 from January 31, 2027) |
| Douban | [douban-api](references/douban-api.md) | 8 | 1, 3, 4 or 6 (1 to 12 from January 31, 2027) |
| Douyin | [douyin-scraper-api](references/douyin-scraper-api.md) | 27 | 1; search 10 |
| Dribbble | [dribbble-api](references/dribbble-api.md) | 3 | 1 or 3 (2 or 6 from January 31, 2027) |
| Facebook | [facebook-scraper-api](references/facebook-scraper-api.md) | 11 | 1 |
| Gab | [gab-social-api](references/gab-social-api.md) | 4 | 1 (2 from January 31, 2027) |
| Hacker News | [hacker-news-api](references/hacker-news-api.md) | 6 | 1, 3, 4 or 10 (1, 6, 8 or 21 from January 31, 2027) |
| Instagram | [instagram-scraper-api](references/instagram-scraper-api.md) | 20 | 1-2 |
| Juejin | [juejin-api](references/juejin-api.md) | 1 | 10 (21 from January 31, 2027) |
| Kuaishou | [kuaishou-scraper-api](references/kuaishou-scraper-api.md) | 14 | 1, 2, 10 or 40 |
| Lemmy | [lemmy-api](references/lemmy-api.md) | 4 | 1 (2 from January 31, 2027) |
| LinkedIn | [linkedin-scraper-api](references/linkedin-scraper-api.md) | 9 | 1-30 (12-72 from January 31, 2027) |
| Lobsters | [lobsters-api](references/lobsters-api.md) | 7 | 1 or 2 (1 or 5 from January 31, 2027) |
| LowEndTalk | [lowendtalk-api](references/lowendtalk-api.md) | 3 | 1 |
| Mastodon | [mastodon-api](references/mastodon-api.md) | 4 | 1 (2 from January 31, 2027) |
| Medium | [medium-api](references/medium-api.md) | 7 | 1, 2 or 4 (2, 5 or 9 from January 31, 2027) |
| Nextdoor | [nextdoor-api](references/nextdoor-api.md) | 2 | 1 (2 from January 31, 2027) |
| NodeSeek | [nodeseek-api](references/nodeseek-api.md) | 5 | 1 or 4 (1 or 9 from January 31, 2027) |
| Patreon | [patreon-api](references/patreon-api.md) | 3 | 1 (2 from January 31, 2027) |
| Pinterest | [pinterest-api](references/pinterest-api.md) | 6 | 1; url-stats 1-2 |
| Product Hunt | [product-hunt-api](references/product-hunt-api.md) | 4 | 1 or 2 (1, 2 or 4 from January 31, 2027) |
| PTT | [ptt-api](references/ptt-api.md) | 6 | 1, 2 or 9 (1, 5 or 19 from January 31, 2027) |
| Reddit | [reddit-search-api](references/reddit-search-api.md) | 14 | 1 |
| Snapchat | [snapchat-api](references/snapchat-api.md) | 4 | 1 (2 from January 31, 2027) |
| SSPAI | [sspai-api](references/sspai-api.md) | 1 | 6 (12 from January 31, 2027) |
| Stack Overflow | [stack-overflow-api](references/stack-overflow-api.md) | 5 | 1, 3, 4 or 9 (1, 6, 9 or 19 from January 31, 2027) |
| Substack | [substack-api](references/substack-api.md) | 7 | 1 or 2 (2 from January 31, 2027) |
| Telegram | [telegram-scraper-api](references/telegram-scraper-api.md) | 8 | 1 |
| Threads | [threads-net-api](references/threads-net-api.md) | 6 | 4 by username; others 2 |
| TikTok | [tiktok-scraper-api](references/tiktok-scraper-api.md) | 24 | 1 |
| Toutiao | [toutiao-api](references/toutiao-api.md) | 7 | 1 or 5 (1 or 10 from January 31, 2027) |
| Truth Social | [truth-social-api](references/truth-social-api.md) | 5 | 1 (2 from January 31, 2027) |
| Tumblr | [tumblr-api](references/tumblr-api.md) | 3 | 1 or 9 (2 or 19 from January 31, 2027) |
| Twitch | [twitch-api](references/twitch-api.md) | 4 | 1 |
| Twitter/X | [twitter-scraper-api](references/twitter-scraper-api.md) | 14 | 1 |
| V2EX | [v2ex-api](references/v2ex-api.md) | 4 | 1, 4, 5 or 6 (1, 9, 11 or 12 from January 31, 2027) |
| VK | [vk-api](references/vk-api.md) | 2 | 1 or 4 (2 or 8 from January 31, 2027) |
| WeChat Channels | [wechat-channels-api](references/wechat-channels-api.md) | 3 | 5 or 6 (10 or 12 from January 31, 2027) |
| WeChat Official Accounts | [wechat-official-accounts-api](references/wechat-official-accounts-api.md) | 8 | 4, 5 or 6 (8, 10 or 12 from January 31, 2027) |
| Weibo | [weibo-scraper-api](references/weibo-scraper-api.md) | 30 | 1 |
| Xiaohongshu | [xiaohongshu-api](references/xiaohongshu-api.md) | 18 | 4 (8 from January 31, 2027) |
| YouTube | [youtube-data-api](references/youtube-data-api.md) | 17 | 1-5 (1-6 from January 31, 2027) |
| Zhihu | [zhihu-api](references/zhihu-api.md) | 27 | 1 |

**Travel**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Airbnb | [airbnb-scraper-api](references/airbnb-scraper-api.md) | 3 | 1 |
| Booking.com | [booking-com-hotel-data](references/booking-com-hotel-data.md) | 3 | 1 |
| Expedia | [expedia-api](references/expedia-api.md) | 4 | 2 (actual cost; 1 on some NZ, KR, ID pages) |
| Google Flights | [google-flights-api](references/google-flights-api.md) | 1 | 1 |
| Google Hotels | [google-hotels-api](references/google-hotels-api.md) | 2 | 1 |
| Tripadvisor | [tripadvisor-reviews-api](references/tripadvisor-reviews-api.md) | 4 | 2 |
| Vrbo | [vrbo-api](references/vrbo-api.md) | 3 | 2 per attempt (search 2-8, property and suggestions 2) |

**Jobs and reviews**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Capterra | [capterra-reviews-api](references/capterra-reviews-api.md) | 3 | 2 |
| G2 | [g2-software-reviews-api](references/g2-software-reviews-api.md) | 3 | 5 |
| Glassdoor | [glassdoor-salary-data](references/glassdoor-salary-data.md) | 4 | 2 |
| Goodreads | [goodreads-api](references/goodreads-api.md) | 14 | 1 |
| Indeed | [indeed-jobs-api](references/indeed-jobs-api.md) | 4 | 2 |
| Reclame Aqui | [reclame-aqui-api](references/reclame-aqui-api.md) | 8 | 1; complaints by shortname 2 |
| Trustpilot | [trustpilot-reviews-api](references/trustpilot-reviews-api.md) | 6 | 2 |
| Yelp | [yelp-business-data](references/yelp-business-data.md) | 3 | 2 |

**Real estate**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| AffordableHousing.com | [affordable-housing-api](references/affordable-housing-api.md) | 6 | 1; search and suggestions 2 |
| Apartment List | [apartment-list-api](references/apartment-list-api.md) | 6 | 1 |
| Compass | [compass-real-estate-api](references/compass-real-estate-api.md) | 3 | 2 |
| Extra Space Storage | [extra-space-storage-api](references/extra-space-storage-api.md) | 5 | 1 |
| HotPads | [hotpads-api](references/hotpads-api.md) | 5 | 1 |
| Lennar | [lennar-homes-api](references/lennar-homes-api.md) | 11 | 1 |
| Movoto | [movoto-api](references/movoto-api.md) | 5 | 1 |
| Public Storage | [public-storage-api](references/public-storage-api.md) | 3 | 1 |
| Realtor.com | [realtor-com-property-data](references/realtor-com-property-data.md) | 6 | 1 |
| Redfin | [redfin-property-data](references/redfin-property-data.md) | 3 | 1 (2 from January 31, 2027) |
| Rent.com | [rent-com-api](references/rent-com-api.md) | 6 | 1 |
| RentCafe | [rentcafe-api](references/rentcafe-api.md) | 6 | 1 |
| Rightmove | [rightmove-property-data](references/rightmove-property-data.md) | 7 | 1 |
| StreetEasy | [streeteasy-api](references/streeteasy-api.md) | 5 | 1 |
| Trulia | [trulia-api](references/trulia-api.md) | 5 | 1 |
| U-Haul | [uhaul-api](references/uhaul-api.md) | 8 | 1 |
| Zillow | [zillow-property-data](references/zillow-property-data.md) | 3 | 1 |

**App stores**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Apple App Store | [apple-app-store-api](references/apple-app-store-api.md) | 3 | 1 |
| Google Play | [google-play-store-api](references/google-play-store-api.md) | 3 | 2 |
| Nintendo eShop | [nintendo-eshop-api](references/nintendo-eshop-api.md) | 6 | 1 |

**Companies and code**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Companies House | [companies-house-api](references/companies-house-api.md) | 4 | 1 |
| Company Enrich | [company-enrichment-api](references/company-enrichment-api.md) | 1 | 10 |
| GitHub | [github-api](references/github-api.md) | 13 | 1; dossier and top-issues 5, profile-velocity 10, user/email 2 |
| SEC EDGAR | [sec-edgar-api](references/sec-edgar-api.md) | 6 | 1 |

**Ads**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| Google Ads Transparency | [google-ads-transparency-api](references/google-ads-transparency-api.md) | 3 | 1 |
| LinkedIn Ad Library | [linkedin-ad-library-api](references/linkedin-ad-library-api.md) | 2 | 6 |
| Meta Ad Library | [meta-ad-library-api](references/meta-ad-library-api.md) | 3 | 1 per page |
| TikTok Ad Library | [tiktok-ad-library-api](references/tiktok-ad-library-api.md) | 3 | 1 |

**Utility**

| Platform | Reference | Endpoints | Credits per call |
|---|---|---|---|
| URL to Markdown | [url-to-markdown-api](references/url-to-markdown-api.md) | 1 | 1; ultra 2 |
| Website Crawler | [website-crawler-api](references/website-crawler-api.md) | 7 | map 1; 1 per page, ultra 2 |
| Website Screenshot | [website-screenshot-api](references/website-screenshot-api.md) | 1 | 1; ultra 5 |

## Setup

Every call reads the key from `SCAVIO_API_KEY`. The quickest way to get one (Node.js 18+) is to sign in from the terminal; it saves the key to the shell profile without printing it:

```bash
npx -y scavio@0.39.2 login
```

Or create a free account at [scavio.dev](https://scavio.dev/?utm_source=agent-skills&utm_medium=skill&utm_campaign=scavio) (50 free credits, no card required), copy the key from the dashboard and export it yourself:

```bash
export SCAVIO_API_KEY=sk_your_key
```

### If you do not have a key yet

An agent running this skill without `SCAVIO_API_KEY` set will get `401` on every call. Sign the user in instead of asking for a key:

1. Run `npx -y scavio@0.39.2 login`. It prints a link and a code, and opens the browser when it can. Show the user both and ask them to open the link, sign in or create a free account, check that the page shows the same code, and click Approve.
2. Run `npx -y scavio@0.39.2 login --wait`. Exit 0 means the key is saved; exit 2 means not approved yet, so run it again (each run waits up to 60 seconds); exit 3 means the user denied it; exit 1 means the code expired or failed, so start again.
3. The key is in the user's shell profile, not in your current shell. `npx -y scavio@0.39.2 status` confirms it works. Tell the user to restart the agent so `SCAVIO_API_KEY` is loaded.
4. A new account starts with 50 credits. Most endpoints cost 1 credit; the Platforms table and each reference say where that differs.

If Node.js is not available, send the user to [dashboard.scavio.dev](https://dashboard.scavio.dev/sign-up?utm_source=agent-skills&utm_medium=skill&utm_campaign=scavio) to copy the key (created automatically at signup) and add it to their shell profile themselves.

Never print, log or paste the key, and never read the shell profile or `~/.config/scavio/credentials.json`. Keep `$SCAVIO_API_KEY` as a variable reference in every example and command. Never ask the user to paste the key into the chat.

## Cross-platform ad search

Three endpoints query the Meta, TikTok, LinkedIn and Google ad libraries in one call and merge the results. Use them when the user wants a brand's or a keyword's ads across platforms; for one platform, use that platform's reference instead.

| Endpoint | Body | Returns in `data` |
|---|---|---|
| `POST /api/v1/ads/search` | `query` (required), `platforms`, `country`, `limit` | `query`, `total`, `platforms` (per-platform `status` and `count`), `ads` |
| `POST /api/v1/ads/advertisers` | `brand` (required), `platforms`, `country` | `brand`, `resolutions` (per platform: `status`, `chosen`, ranked `candidates` with `id`, `confidence`) |
| `POST /api/v1/ads/dossier` | `brand` (required), `platforms`, `country`, `limit`, optional `meta_page_id`, `linkedin_company_id`, `google_advertiser_id` | `brand`, `resolved`, `summary` (`total_ads`, `platforms_active`, `by_platform`, `date_range`), `platforms`, `ads` |

- `platforms` is any of `meta`, `tiktok`, `linkedin`, `google` (default all four). `country` is ISO2, default `US`. `limit` is ads kept per platform, default 30, max 100.
- Each ad in `ads` has the same shape on every platform: `platform`, `ad_id`, `advertiser` (`name`, `id`, `profile_url`, `domain`), `creative` (`type`, `headline`, `body`, `cta`, `media_urls`), `landing_page`, `first_seen`, `last_seen`, `regions`, `metrics`, `is_active`, `detail_url`.
- Cost is per platform that answers: meta 1, tiktok 1, google 1-2, linkedin 6 (a dossier can spend up to 2 on Meta). A platform that errors is not billed. All four platforms: up to 10 credits for a search, 9 to resolve advertisers, 11 for a dossier. Narrow `platforms` when the user only needs some.
- If the dossier picked the wrong advertiser, call `/api/v1/ads/advertisers`, pick the right `id` from `candidates`, and pass it as `meta_page_id`, `linkedin_company_id` or `google_advertiser_id`.

## Request format

- Base URL `https://api.scavio.dev`. Most endpoints are `POST /api/v1/<platform>/<resource>`; the Google verticals and many TikTok, TikTok Shop, Instagram, YouTube, X, Reddit, Threads, Douyin and Kuaishou endpoints are `POST /api/v2/...`. One platform can have both. The reference gives the exact path, so copy it from there.
- Every request is a `POST` with a JSON body and the header `Authorization: Bearer $SCAVIO_API_KEY`.
- Every successful response is the envelope `{ data, response_time, credits_used, credits_remaining }`. A top-level `warnings` array appears only when the request carried a retired parameter.
- Unknown parameters are ignored, not rejected. A `200` does not prove a parameter was honoured; check the response against what was asked.
- A parameter sent as an empty string is treated as omitted.
- `GET /api/v1/usage` with the same header returns `plan`, `credit_balance`, `purchased_credits` and `searches_used`, and costs nothing.

```bash
curl -s -X POST https://api.scavio.dev/api/v2/reddit/search \
  -H "Authorization: Bearer $SCAVIO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "best mechanical keyboard"}'
```

## Cost gate

Run this before every paid call. Costs in the references are per call; a loop over pages, ids or hashtags multiplies them.

```text
Cost check
Endpoint: POST /api/<v1 or v2>/<platform>/<resource>
Unit: N credits per call (from the reference)
Calls: how many, and why (pages x items, one per id, ...)
Total: unit x calls
Balance: credits_remaining from the last response, or GET /api/v1/usage -> balance after this job
```

Rules:
- Prefer the cheapest endpoint that fully answers the question. Do not fetch extra pages, replies, transcripts, followers or detail rows the user did not ask for.
- If the user already asked to run this exact request, the cost line is enough; do not add a redundant confirmation. Ask before widening the paid scope.
- After the call, report `credits_used` and `credits_remaining` from the response, not the estimate.
- Billing happens when a request is answered. A `400`, `401`, `402` or `429` is never billed, and neither is a `502` or `503`. Some `404` answers on v1 endpoints are billed because the lookup did complete; each reference says which. There are no refunds, so never retry in a tight loop.

Plans, for sizing a job:

| Plan | Price | Credits | Concurrent requests |
|---|---|---|---|
| Free | $0 | 50 one-time | 1 |
| Pay As You Go | $0.01 per credit, 2,500 minimum | as purchased | 1 |
| Hobby | $15/mo ($12/mo yearly) | 3,000/mo | 1 |
| Project | $30/mo ($24/mo yearly) | 10,000/mo | 5 |
| Bootstrap | $100/mo ($79/mo yearly) | 50,000/mo | 10 |
| Startup | $250/mo ($199/mo yearly) | 150,000/mo | 15 |
| Growth | $500/mo ($399/mo yearly) | 500,000/mo | 50 |

## Batch jobs (many calls at once)

When a job needs more than a few dozen calls (a price check across many SKUs, every product at every store, a list of ids), send them as one batch instead of a loop. Scavio runs the items in the background at the plan's concurrency, retries temporary failures, and keeps results for 7 days. No 429 handling is needed.

- `POST /api/v1/batch` with `{"requests": [{"endpoint": "/api/v1/walmart/product", "body": {"product_id": "13544111159"}, "ref": "sku-1"}]}`, or a `matrix`: `{"endpoint": ..., "body": {...shared fields}, "expand": {"product_id": [...], "store_id": [...]}}` makes one item per combination. Both can be sent together; duplicates are removed. Returns `202` with the batch `id` and `estimated_credits`.
- `GET /api/v1/batch/{id}?limit=1&include_response=false` - progress: `status`, `succeeded`, `failed`, `skipped`, `queued`, `running`, `credits_used`. Poll every few seconds until `status` is finished and `queued` and `running` are both 0.
- Then `GET /api/v1/batch/{id}?cursor=...` pages items in input order with each endpoint's full response, or `GET /api/v1/batch/{id}/results` streams every item as one JSON line. `DELETE /api/v1/batch/{id}` cancels; items not started are skipped and never billed.
- Every item costs exactly what the single call costs, billed when it runs; failed and skipped items, polling and cancelling are free. Put the batch through the cost gate as unit x items, using `estimated_credits`.
- Items per batch: Free 25, Pay As You Go 2,000, Hobby 1,000, Project 2,000, Bootstrap 5,000, Startup and above 10,000. Batch, Extract, company enrich, ad dossier and Maps geo-grid endpoints cannot be batch items.
- Docs: [scavio.dev/docs/batch](https://scavio.dev/docs/batch?utm_source=agent-skills&utm_medium=skill&utm_campaign=scavio)

## Failure handling

- `400` - an invalid or missing parameter. Re-read the reference and fix the body; nothing was billed.
- `401` - the API key is missing or invalid. Check `SCAVIO_API_KEY`.
- `402` - out of credits. The body carries `credit_balance`, a `message` and `billing_url`. Stop, report the balance and the link; the same key keeps working after a top-up.
- `404` - the platform had nothing for that id. Normal on some endpoints (the reference says which) and sometimes billed. Skip the item; do not retry it.
- `410` - the endpoint was retired. Do not retry; the reference names the replacement if there is one.
- `429` - too many requests in flight for the plan. Scavio limits concurrency, not requests per minute. The body carries `plan`, `concurrency`, `in_flight`, `retry_after`, `docs_url` and `batch_docs_url`, and the response sets `Retry-After: 1`. Wait for an in-flight request to finish, retry, and cap the worker pool at the plan's concurrency, or send the calls as one batch job. Nothing was billed.
- `502` / `503` - the platform is temporarily unavailable. Wait a few seconds and retry slowly; the request already spent an internal retry budget. Nothing was billed.
- If the response has no `data` key, branch on the status code, never on a field inside `data`.

## Workflow

1. Identify the platform and the resource the user wants.
2. Open that platform's reference and pick the cheapest endpoint that answers.
3. Resolve `SCAVIO_API_KEY`. If it is not set, stop and tell the user how to set it.
4. Show the cost gate.
5. Call the endpoint exactly as the reference shows it, then report the data with `credits_used` and `credits_remaining`.

Multi-platform requests: open each reference, then run the calls sequentially or with at most the plan's concurrency in flight. More than a few dozen calls: send them as one batch job (see Batch jobs). Retail price comparisons start with Google Shopping for the cross-merchant view, then go per retailer. Ambiguous platform ("get the profile for nike"): ask which platform before spending.

## Other ways to call Scavio

- Python and JavaScript SDKs: `scavio` on PyPI and npm
- Hosted MCP server: [mcp.scavio.dev](https://mcp.scavio.dev)
- Docs: [scavio.dev/docs](https://scavio.dev/docs?utm_source=agent-skills&utm_medium=skill&utm_campaign=scavio)
