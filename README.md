[LAYRS_README.md](https://github.com/user-attachments/files/36077899/LAYRS_README.md)
# LAYR-A-Library-Companion<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=venom&height=230&color=0:09090b,45:17171d,100:5b4a91&text=LAYRS&fontSize=82&fontColor=F5F3FF&fontAlignY=42&desc=YOUR%20LIBRARY.%20YOUR%20LAYERS.&descSize=15&descAlignY=64&animation=fadeIn"
    width="100%"
    alt="LAYRS — Your library. Your layers."
  />
  <br/>

  <img
    src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=14&duration=2800&pause=900&color=B9B2D8&center=true&vCenter=true&width=650&lines=A+customizable+desktop+companion.;Discover+games.+Explore+your+library.;A+different+layer+for+your+PC+gaming+experience."
    alt="Animated LAYRS tagline"
  />

  <br/><br/>

  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS-24232B?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
  <img src="https://img.shields.io/badge/DESKTOP-TAURI-6D5BA6?style=for-the-badge&logo=tauri&logoColor=white" alt="Tauri"/>
  <img src="https://img.shields.io/badge/FRONTEND-REACT-24232B?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/FOCUS-CUSTOMIZATION-24232B?style=for-the-badge" alt="Customization"/>
  <br/>
  <img src="https://img.shields.io/badge/STEAM_DISCOVERY-PUBLIC_DATA-6D5BA6?style=flat-square" alt="Public Steam discovery"/>
  <img src="https://img.shields.io/badge/NO_LOGIN-REQUIRED-24232B?style=flat-square" alt="No login required"/>
  <img src="https://img.shields.io/badge/PROJECT-ACTIVELY_DEVELOPING-24232B?style=flat-square" alt="Actively developing"/>
</div>

---

## A different way to experience your game library.

**LAYRS** is a customizable desktop companion built around your PC gaming library and the discovery of what to play next.

It brings your games, public Steam Store information, and interface customization into one focused desktop experience. Browse and research games, move between your library and store information, and shape the interface around your preferences.

LAYRS is designed to complement the platforms you already use—not replace them.

<div align="center">
  <h3>DISCOVER &nbsp; · &nbsp; ORGANIZE &nbsp; · &nbsp; CUSTOMIZE &nbsp; · &nbsp; PLAY</h3>
  <sub>Your games stay yours. Your experience gets another layer.</sub>
</div>

## What is LAYRS?

Most launchers focus on getting you into a game. LAYRS takes a wider view of the experience surrounding it.

- **Your library:** browse your existing game collection and launch games through the existing Steam integration.
- **Game discovery:** explore publicly available Steam Store listings without signing in.
- **Game information:** research available descriptions, artwork, media, reviews, prices, requirements, and release details.
- **Your interface:** use themes, custom artwork, layout choices, and personal display settings.
- **A little more character:** subtle motion, interactive backgrounds, and responsive card effects give the desktop experience its own identity.

## The experience

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>▦ &nbsp; Library</h3>
      Browse your existing collection in a presentation designed to feel consistent with the Store. Switch between grid, list, and compact layouts, use available artwork, and retain room for customization.
    </td>
    <td width="50%" valign="top">
      <h3>⌕ &nbsp; Store & discovery</h3>
      Explore public Steam Store information through Discover, Top Sellers, New & Trending, Special Offers, Upcoming Releases, Free to Play, Demos, and genre browsing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>▤ &nbsp; Game details</h3>
      Open dedicated information pages with available descriptions, release information, developers, publishers, artwork, screenshots, trailers, reviews, system requirements, and related information.
    </td>
    <td width="50%" valign="top">
      <h3>✳ &nbsp; Customization</h3>
      Shape the interface with themes, display settings, layout options, and custom game artwork. The goal is flexibility without turning the launcher into a settings maze.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>◌ &nbsp; Ambient interface</h3>
      Lightweight background motion, an interactive Rive touch-grid background, and restrained page transitions add atmosphere while keeping the interface readable.
    </td>
    <td width="50%" valign="top">
      <h3>✧ &nbsp; Responsive game cards</h3>
      Interactive card tilt, lift, depth, and pointer-following light bring a more tactile feel to library and Store artwork. The artwork moves; the information stays readable.
    </td>
  </tr>
</table>

## Public Steam discovery. No account required.

The Store experience is built around publicly accessible Steam storefront information.

Browse and research games without creating a LAYRS account, signing into Steam, linking a Steam profile, or supplying a personal API key.

**The division is intentional:**

| LAYRS | Steam |
|:--|:--|
| Discover games | Account ownership |
| Browse public listings | Purchases and payments |
| View available game information | Checkout |
| Explore prices and discounts | Account and library services |
| Open official game pages | Transactions |

When you're ready to purchase, use **View on Steam** or **Open on Steam** to continue on the official Steam platform.

LAYRS does not provide an in-app checkout, shopping cart, wallet, or payment flow.

> **LAYRS is the discovery layer. Steam remains the commerce and account platform.**

## Designed to stay yours

Customization should be useful, not invasive.

- No LAYRS registration requirement.
- No mandatory Steam sign-in or account linking for Store discovery.
- No Steam account credentials or Steam API key required for public Store browsing.
- No in-app purchasing or payment processing.
- Local interface preferences can be stored on your device.
- A locally saved favorite or preference is not represented as a Steam account feature.

Public Store information is retrieved from Steam's storefront. Availability, regional pricing, discounts, and individual data fields can vary. Missing information is not fabricated.

## Built with restraint

LAYRS aims for a polished desktop interface without unnecessary visual or technical weight.

**Visual direction**
- Graphite and near-black surfaces.
- Clear typography and restrained violet accents.
- Consistent spacing, iconography, and visual hierarchy.
- Sharp game artwork with support for custom imagery.
- Motion that adds feedback and atmosphere without competing with content.

**Performance direction**
- Lightweight CSS-based ambient effects where practical.
- Limited, compositor-friendly animation.
- No large 3D rendering framework for background effects.
- Reduced-motion and window-visibility handling for ambient motion.
- Cached and spaced storefront requests rather than repeatedly loading the same information.

## Technology

<div align="center">
  <img src="https://img.shields.io/badge/Rust- desktop%20runtime-24232B?style=flat-square&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Tauri-desktop%20shell-6D5BA6?style=flat-square&logo=tauri&logoColor=white" alt="Tauri"/>
  <img src="https://img.shields.io/badge/React-frontend-24232B?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-frontend%20logic-24232B?style=flat-square&logo=typescript&logoColor=3178C6" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/WebView2-Windows-24232B?style=flat-square&logo=microsoftedge&logoColor=white" alt="WebView2"/>
  <img src="https://img.shields.io/badge/Rive-interactive%20motion-6D5BA6?style=flat-square" alt="Rive"/>
</div>

LAYRS uses a Rust/Tauri desktop shell with a React and TypeScript interface. The Windows desktop experience uses WebView2. Motion and visual effects are integrated into the existing application rather than relying on a heavyweight 3D background engine.

## Development status

LAYRS is actively evolving. The core desktop launcher, library experience, public Store discovery, game information views, themes, and visual customization are in place. The project continues to receive interface refinements, integration checks, and performance-focused improvements.

### Current focus

- Continue refining the library and game detail experience.
- Improve consistency across themes, layouts, and artwork.
- Polish interactive card behavior and visual feedback.
- Validate Store media behavior in the native desktop window.
- Preserve reliable game launching and existing user preferences as new features are added.

## Important notes

- LAYRS is a third-party companion frontend, not an official Steam client.
- Steam Store information is public storefront data and may vary by region or availability.
- Links that lead to purchases, account actions, or ownership operations open the official Steam platform.
- Store data availability depends on the public source and is not guaranteed for every field or title.

---

<div align="center">
  <h3>LAYRS</h3>
  <sub>A more personal layer for your PC gaming experience.</sub>
  <br/><br/>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6D5BA6,45:282432,100:09090b&height=115&section=footer" width="100%" alt="LAYRS footer"/>
</div>
