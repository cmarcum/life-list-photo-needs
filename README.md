# Life List Photo Needs

Shows which species on your eBird life list you have not photographed yet. Everything runs in your browser.

## Use it

1. Log into eBird on a computer.
2. Life list: **My eBird**, then **Species observed** ([world life list](https://ebird.org/lifelist?time=life&r=world)), then **Download (CSV)**.
3. Photos: **My eBird**, then **Species with photos** ([media catalog](https://media.ebird.org/catalog)), then **Export**.
4. Choose both files on the page.

## Deploy

Pushes to `main` deploy to Cloudflare Pages through `.github/workflows/deploy.yml`. Add two repository secrets under Settings, Secrets and variables, Actions:

- `CLOUDFLARE_API_TOKEN`: a token with the Account, Cloudflare Pages, Edit permission
- `CLOUDFLARE_ACCOUNT_ID`: your Cloudflare account ID

See [Cloudflare's guide](https://developers.cloudflare.com/pages/how-to/use-direct-upload-with-continuous-integration/).

## License

Site code is under the [MIT License](LICENSE). Stickers are by [Huashu (alchaincyf)](https://github.com/alchaincyf/huashu-bird-sticker), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [NOTICE.md](NOTICE.md).

AI agents: see [AGENTS.md](AGENTS.md).
