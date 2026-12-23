```mermaid
---
config:
  htmlLabels: false
  flowchart:
    htmlLabels: false
    nodeSpacing: 40
    rankSpacing: 56
    padding: 18
    wrappingWidth: 4000
  themeCSS: |
    .node rect { stroke-width: 1.5px !important; rx: 12px; ry: 12px; filter: none !important }
    .cluster rect { fill: none !important; stroke: none !important; filter: none !important }
    .node text { font: 400 17px system-ui, -apple-system, "Segoe UI", sans-serif !important }
    .node .row:first-child tspan { font-weight: 600 }
    .node .row ~ .row { fill-opacity: .65 }
    .flowchart-link { stroke-width: 2px !important; stroke-dasharray: 5 6 !important; stroke-linecap: round }
    .marker, .marker path { fill: none !important; stroke: none !important }

    .edgeLabel rect, .edgeLabel .background { fill: none !important; opacity: 0 !important }
    .edgeLabel text { font: 400 14px system-ui, -apple-system, "Segoe UI", sans-serif !important; fill-opacity: .65; transform: translateY(-13px) }

    .isim rect { fill: none !important; stroke: none !important }
    .isim text { font: 800 176px/1 system-ui, -apple-system, "Segoe UI", sans-serif !important; word-spacing: -.274em; letter-spacing: -.02em }
    .isim tspan tspan { font-weight: 800; stroke: #2f81f7; stroke-width: 2.5px; stroke-dasharray: 620; animation: ciz 10s cubic-bezier(.6, 0, .2, 1) infinite both }
    .isim tspan tspan:nth-child(2) { animation-delay: .09s }
    .isim tspan tspan:nth-child(3) { animation-delay: .18s }
    .isim tspan tspan:nth-child(4) { animation-delay: .27s }
    .isim tspan tspan:nth-child(5) { animation-delay: .36s }
    .isim tspan tspan:nth-child(6) { animation-delay: .45s }
    .isim tspan tspan:nth-child(7) { animation-delay: .54s }
    @keyframes ciz {
      0% { stroke-dashoffset: 620; stroke-opacity: 1; fill-opacity: 0 }
      16% { stroke-dashoffset: 0; stroke-opacity: 1; fill-opacity: 0 }
      22%, 92% { stroke-dashoffset: 0; stroke-opacity: 0; fill-opacity: 1 }
      97%, 100% { stroke-dashoffset: 620; stroke-opacity: 0; fill-opacity: 0 }
    }

    .k1 rect { animation: k1 10s infinite both }
    .k2 rect { animation: k2 10s infinite both }
    .k3 rect { animation: k3 10s infinite both }
    .k4 rect { animation: k4 10s infinite both }
    @keyframes k1 { 0%, 14% { stroke: #2f81f7; fill: #2f81f726 } 22%, 26% { stroke: #8b949e66; fill: #2f81f700 } 29%, 34% { stroke: #2f81f7; fill: #2f81f726 } 40%, 94% { stroke: #8b949e66; fill: #2f81f700 } 98%, 100% { stroke: #2f81f7; fill: #2f81f726 } }
    @keyframes k2 { 0%, 38% { stroke: #8b949e66; fill: #2f81f700 } 41%, 45% { stroke: #2f81f7; fill: #2f81f726 } 50%, 82% { stroke: #8b949e66; fill: #2f81f700 } 85%, 88% { stroke: #2f81f7; fill: #2f81f726 } 93%, 100% { stroke: #8b949e66; fill: #2f81f700 } }
    @keyframes k3 { 0%, 49% { stroke: #8b949e66; fill: #2f81f700 } 52%, 56% { stroke: #2f81f7; fill: #2f81f726 } 60%, 72% { stroke: #8b949e66; fill: #2f81f700 } 75%, 78% { stroke: #2f81f7; fill: #2f81f726 } 83%, 100% { stroke: #8b949e66; fill: #2f81f700 } }
    @keyframes k4 { 0%, 60% { stroke: #8b949e66; fill: #2f81f700 } 63%, 68% { stroke: #2f81f7; fill: #2f81f726 } 74%, 100% { stroke: #8b949e66; fill: #2f81f700 } }

    [id*="yol1"] { animation: yol1 10s linear infinite both !important }
    [id*="yol2"] { animation: yol2 10s linear infinite both !important }
    [id*="yol3"] { animation: yol3 10s linear infinite both !important }
    @keyframes yol1 { 0%, 31% { stroke: #8b949e66; stroke-dashoffset: 0 } 33% { stroke: #2f81f7 } 40% { stroke: #2f81f7 } 42%, 86% { stroke: #8b949e66; stroke-dashoffset: -66 } 88% { stroke: #2f81f7 } 96% { stroke: #2f81f7 } 98%, 100% { stroke: #8b949e66; stroke-dashoffset: 0 } }
    @keyframes yol2 { 0%, 42% { stroke: #8b949e66; stroke-dashoffset: 0 } 44% { stroke: #2f81f7 } 51% { stroke: #2f81f7 } 53%, 76% { stroke: #8b949e66; stroke-dashoffset: -66 } 78% { stroke: #2f81f7 } 84% { stroke: #2f81f7 } 86%, 100% { stroke: #8b949e66; stroke-dashoffset: 0 } }
    @keyframes yol3 { 0%, 53% { stroke: #8b949e66; stroke-dashoffset: 0 } 55% { stroke: #2f81f7 } 62% { stroke: #2f81f7 } 64%, 66% { stroke: #8b949e66; stroke-dashoffset: -66 } 68% { stroke: #2f81f7 } 74% { stroke: #2f81f7 } 76%, 100% { stroke: #8b949e66; stroke-dashoffset: 0 } }

    @keyframes kay { to { transform: translate(-190px, -50px) } }
    @media (max-width: 500px) {
      .isim text { animation: kay .3s .6s ease-out forwards }
      .k1, .k2, .k3, .k4, .flowchart-link, .edgeLabel { opacity: 0 !important }
    }
    @media (prefers-reduced-motion: reduce) { * { animation: none !important } .isim tspan tspan { stroke: none } .node rect { fill: none !important } .node:not(.isim) rect, .flowchart-link { stroke: #8b949e66 !important } }
---
flowchart TB
  accTitle: Exesayc, full-stack web geliştirici
  accDescr: Bir istek tarayıcıdan arayüze, sunucuya ve veritabanına gidip dönüyor. Dönünce Exesayc yazısı çiziliyor.
  subgraph akis [" "]
    direction LR
    a["Tarayıcı
    HTML, CSS"]:::k1 yol1@-- "istek" --- b["Arayüz
    React, Next.js"]:::k2 yol2@-- "API" --- c["Sunucu
    Node.js, PHP"]:::k3 yol3@-- "SQL" --- d["Veritabanı
    MySQL, MongoDB"]:::k4
  end
  isim["E x e s a y c"]:::isim
  akis ~~~ isim
```

**Merhaba, ben Mert.** [Goat Development](https://goatdev.com.tr) çatısı altında işletmelere kurumsal web siteleri ve web uygulamaları geliştiriyorum. Arayüzden sunucuya projenin tamamını üstleniyorum; önceliğim hız, sade tasarım ve kolay kullanım. Türkçe ve İngilizce çalışıyorum.

### Projeler

**[clux](https://github.com/exesayc/clux)**<br>
Windows için Dynamic Island tarzı kontrol barı. Müziği, uygulama seslerini ve Discord'u tek yerden yönetir, internetsiz çalışan Türkçe ses tanımayla sesli komut alır.<br>
`Electron` `PowerShell` `Vosk`

**[Racoon Launcher](https://github.com/exesayc/racoon)**<br>
Minecraft: Java Edition için launcher. Kendini günceller, Discord'da ne oynadığını gösterir, arkadaş listesi kendi Node.js sunucusunda çalışır.<br>
`Electron` `React` `Node.js`

### Teknolojiler

<table>
  <tr><td><b>Arayüz</b></td><td>HTML, CSS, JavaScript, TypeScript, React, Next.js, Tailwind CSS</td></tr>
  <tr><td><b>Sunucu</b></td><td>Node.js, Express, Python, PHP, Laravel</td></tr>
  <tr><td><b>Veritabanı</b></td><td>MySQL, MongoDB</td></tr>
  <tr><td><b>Araçlar</b></td><td>Git, GitHub, VS Code, Linux, Docker, Figma</td></tr>
</table>

### İletişim

Bir projen varsa [exesayc@goatdev.com.tr](mailto:exesayc@goatdev.com.tr) adresine yaz. Discord'da `monsyd.dev`, Instagram'da [@exesayc](https://instagram.com/exesayc) olarak bulabilirsin.
