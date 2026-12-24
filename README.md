# SSH: shrimp farm management

A web app that follows a shrimp crop from seed stocking to the harvest bill. An ESP32-S3 on the weighing scale sends each reading straight to the browser, so nobody has to copy numbers by hand. Built by me. A friend tested it and helped find bugs.

Commits from `cbsbiacc-hue` and `FNAIENNN` are both mine.

**[Open the live app](https://ssh-app.vercel.app)** and choose **Try the demo**. No account is needed.

![Trail netting: which tanks are ready to be sampled](docs/trail-netting.jpg)

<sub>Screenshots show demo data.</sub>

## What it does

- **Seed:** sections and tanks, seed orders, stocking, vehicle booking, seed exchange between tanks
- **Trail netting:** a tank becomes eligible 45 days after stocking, and the next netting is due within 7 days of the last one
- **Harvest:** live weighing, grading, billing and signatures
- **Payments:** cash, UPI and bank requests through one shared flow, with proof attached
- **Reports:** PDF bills, CSV export and feed charts

![Harvest dashboard](docs/harvest.jpg)

## How the scale works

The scale hook is in [`useESP32Scale.js`](src/features/harvest/hooks/useESP32Scale.js).

1. The ESP32-S3 connects over WebSocket, USB serial or Bluetooth. A built-in simulator lets you try it without the hardware.
2. The app subtracts the empty crate weight.
3. When the reading has been stable for 1.2 seconds, it is saved once.

The [harvest runbook](HARVEST_RUNBOOK.md) covers the full setup.

## Run it

You need Node.js 20.19 or newer.

```bash
git clone https://github.com/FNAIENNN/ssh-app.git
cd ssh-app
npm install
npm run dev
```

It starts in demo mode, with data stored in your browser. To use a real database, copy `.env.example` to `.env`, fill in your Supabase project, and run the files in `supabase/migrations` in order.

Run the tests:

```bash
node --test tests/*.js
```

## How it is built

| Part | Choice |
|---|---|
| Interface | React 18, Vite, Tailwind CSS, React Router |
| Data and sign-in | Supabase: PostgreSQL, Auth, Realtime, Storage |
| Access | Row level security. Each user reads and writes only the sites they belong to |
| Documents | jsPDF, html2pdf, CSV |

| Folder | What it holds |
|---|---|
| `src/features` | One folder per area: seed, trail netting, harvest, food |
| `src/components` | Shared cards, tables, payments and layout |
| `src/lib` | Supabase client and the demo mode client |
| `supabase/migrations` | Tables and access rules |
| `tests` | Tests for seed orders, packing, media and tank cards |
