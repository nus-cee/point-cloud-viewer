# Point Cloud Viewer

A 3D point cloud visualization tool built with Next.js and Three.js. Upload PLY files to visualize and interact with 3D point cloud data.

## Features

- Upload PLY files (ASCII format) via drag-and-drop or file browser
- 3D visualization with orbit controls (rotate, zoom, pan)
- Configurable point rendering (size, shape, opacity)
- Vertex colors or uniform color mode
- Toggle axes and grid helpers for spatial reference
- Sample PLY files included (`public/point-cloud/`)

## Tech Stack

- **Next.js 16** — React framework
- **Three.js** + **@react-three/fiber** + **@react-three/drei** — 3D rendering
- **Tailwind CSS v4** — Styling

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to use the viewer.

## Project Structure

```
src/
├── app/
│   ├── layout.tsx              # Root layout
│   ├── page.tsx                # Redirects to /point-cloud
│   ├── globals.css             # Global styles
│   └── point-cloud/
│       ├── page.tsx            # Point cloud page (server component)
│       └── PointCloudPageClient.tsx  # Client-side orchestrator
├── components/
│   ├── point-cloud/
│   │   ├── PointCloudUpload.tsx      # File upload with drag-and-drop
│   │   ├── PointCloudViewer.tsx      # Three.js 3D viewer
│   │   └── PointCloudControlPanel.tsx # Viewer settings panel
│   └── ui/
│       └── button.tsx                # Button component
└── lib/
    ├── ply-parser.ts           # PLY file parser
    ├── viewer-settings.ts      # Viewer settings types
    └── utils.ts                # Utility functions
```
