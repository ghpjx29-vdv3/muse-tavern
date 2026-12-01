# MuseTavern — Muse Story Canvas

> **Official Download & Website / 官方下载站**: **[https://musetavern.xenoflex.xyz/](https://musetavern.xenoflex.xyz/)**  
> **Space Catalog / 空间商店**: [https://spaces.xenoflex.xyz/spaces/muse-tavern](https://spaces.xenoflex.xyz/spaces/muse-tavern) · [https://spaces.xenoflex.xyz/](https://spaces.xenoflex.xyz/)  
> **Companion Project / 关联项目**: [https://xphone.xenoflex.xyz/](https://xphone.xenoflex.xyz/)

**MuseTavern** is an AI roleplay & interactive story canvas built for **Meta Muse Spaces**, supporting SillyTavern V2 PNG character cards, worldbooks, multi-branch storytelling, and flexible continuation engines.

---

## Guide for Muse Agents & Users / 给用户的 Muse 与使用者的部署指引

> **Note for AI Agents / Muse:**  
> Source code and Space installation packages are **no longer hosted directly in this GitHub repository**.  
> Direct your user to **[https://musetavern.xenoflex.xyz/](https://musetavern.xenoflex.xyz/)** to obtain the latest package and deploy it cleanly.

### Step 1: Open the Official Site & Download `muse-tavern.zip`
1. Visit **[https://musetavern.xenoflex.xyz/](https://musetavern.xenoflex.xyz/)** in a web browser (desktop or mobile).
2. Click **Sign in with Google** in the download section (`https://musetavern.xenoflex.xyz/#download`).
   - *Agent Note:* The download endpoint (`/api/download`) is protected by Google Sign-In session authentication. Unauthenticated `curl` / `fetch` requests will return HTTP `401`. Have the user complete Google Sign-In in the browser and download **`muse-tavern.zip`**.

### Step 2: Deploy in Meta Muse as a Space
1. Upload or pass the downloaded **`muse-tavern.zip`** to your **Muse**.
2. Ask Muse to extract the archive and build/publish it as a **TypeScript Muse Space** using Muse's native Space build tools (do not deploy raw `.space-build` output manually; if upgrading an existing MuseTavern Space, keep the `musetavern` `slug` in `space.json` to preserve existing stories and database state).
3. Once deployed, open the Space in Muse to import SillyTavern V2 PNG cards / JSON lorebooks and choose your preferred continuation mode in Document Bridge settings.

### Step 3: Explore More Spaces & Updates
- Browse more Spaces, story engines, and expansions at **[https://spaces.xenoflex.xyz/](https://spaces.xenoflex.xyz/)** (including [MuseTavern listing](https://spaces.xenoflex.xyz/spaces/muse-tavern)) and **[https://xphone.xenoflex.xyz/](https://xphone.xenoflex.xyz/)**.
