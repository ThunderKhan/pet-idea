# The Animal Kingdom — Kuching website concept

**Independent, unsolicited website prototype — not the official website of The Animal Kingdom Sdn Bhd.**

This branch adapts the existing MIT-described Pet Idea project into a locally relevant pet-supplies storefront concept for a potential freelance pitch. The original project is by Radek Drweski and design collaborator Piotr Marchewka. Confirm the upstream license and rights for all assets before commercial use; the fork currently has no standalone LICENSE file and its package.json declares ISC, while README describes MIT.

## Demo scope

- Responsive catalogue design featuring cats, dogs, small pets, aquatics, and pet accessories.
- Browse/filter illustrative product categories and enquire about a basket via WhatsApp.
- Location details and public social links sourced from publicly available business listings.
- Clear prototype disclaimer; no payment, inventory integration, live prices, authentication, or unverified promises.

## Confirmed public details / sources

- Business: The Animal Kingdom Sdn Bhd Pet Shop (HQ Satok / Jalan Nanas, Kuching)
- Address: Lot 457, 458, 459, Section 10, Jalan Nanas, Lorong Nanas No. 2, 93400 Kuching, Sarawak, Malaysia.
- General branch enquiries shared in public posts: WhatsApp +60 14-393 4448; HQ listing telephone: +60 13-802 4448.
- Social: https://www.facebook.com/TheAnimalKingdomSdnBhd/ ; https://www.instagram.com/theanimalkingdomsb/
- Sources: https://www.findglocal.com/MY/Kuching/207092339313801/The-Animal-Kingdom-Sdn-Bhd-Pet-Shop and https://www.bizmalay.com/en/the-animal-kingdom-sdn-bhd-hq-jalan-013-802-4448

Actual store stock, images, promotional prices, and delivery terms must be approved by the business before publication. Illustrative catalogue photos are from Unsplash Source images and are not claims about the business's inventory.

## Run

This branch contains a new standalone static prototype in `prototype/index.html` so it can be deployed quickly without changing or breaking the historical Webpack application:

```sh
python -m http.server 8080 -d prototype
```

Then visit http://localhost:8080. Alternatively host the `prototype` directory as static content (GitHub Pages / Cloudflare Pages).

## Original project

See the root README for the original Pet Idea app and its Webpack development commands. This prototype is a pitch concept and should not be represented as endorsed by Animal Kingdom.
