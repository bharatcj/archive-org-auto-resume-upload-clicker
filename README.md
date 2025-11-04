# Archive.org - Auto Resume Upload Clicker

Clicks a “Resume Uploading” button automatically whenever it becomes visible. Paste the snippet into DevTools or use the bookmarklet to keep uploads moving even if the page shows a “Slow Down / Resume Uploading” flow.

> Selector targeted by default:  
> `button.blue_button.font14.js-uploader-resume_upload`  
> Change it in the code if your site uses a different selector.

---

## Quick Start (DevTools console)

1. Open the page where the upload button appears.
2. Open Developer Tools → **Console**.
3. Paste the snippet below and press **Enter**.

```javascript
(()=>{const targetSel='button.blue_button.font14.js-uploader-resume_upload';let io=null;const observed=new WeakSet();let lastClick=0;const cooldown=1500;const getEls=()=>Array.from(document.querySelectorAll(targetSel));const isVisible=el=>{if(!el||el.disabled)return false;const s=getComputedStyle(el);if(s.display==='none'||s.visibility==='hidden'||s.visibility==='collapse'||parseFloat(s.opacity)<0.01)return false;let p=el.parentElement;while(p){const ps=getComputedStyle(p);if(ps.display==='none'||ps.visibility==='hidden'||ps.visibility==='collapse'||parseFloat(ps.opacity)<0.01)return false;p=p.parentElement;}const r=el.getBoundingClientRect();if(r.width===0||r.height===0)return false;const vh=window.innerHeight||document.documentElement.clientHeight;const vw=window.innerWidth||document.documentElement.clientWidth;return r.bottom>0&&r.right>0&&r.top<vh&&r.left<vw;};const maybeClick=el=>{const now=Date.now();if(now-lastClick<cooldown)return;if(isVisible(el)){lastClick=now;el.click();}};const ensureObserved=el=>{if(!io)return;if(!observed.has(el)){observed.add(el);io.observe(el);}};const scan=()=>{getEls().forEach(el=>{ensureObserved(el);maybeClick(el);});};io=new IntersectionObserver(entries=>{for(const e of entries){if(e.isIntersecting)maybeClick(e.target);}},{threshold:[0,0.01,0.1,0.5,1]});const mo=new MutationObserver(scan);mo.observe(document.documentElement,{childList:true,subtree:true,attributes:true,attributeFilter:['style','class','hidden','aria-hidden']});window.addEventListener('scroll',scan,true);window.addEventListener('resize',scan,true);setInterval(scan,400);scan();})();
````

The script:

* Watches the DOM for the button
* Detects when it becomes visible in the viewport
* Clicks it with a small cooldown to prevent spam

---

## Bookmarklet

Create a bookmark, set the URL to this one-liner, then click it on the upload page:

```
javascript:(()=>{const e='button.blue_button.font14.js-uploader-resume_upload';let t=null;const n=new WeakSet();let o=0;const i=1500,c=()=>Array.from(document.querySelectorAll(e)),l=e=>{if(!e||e.disabled)return!1;const t=getComputedStyle(e);if('none'===t.display||'hidden'===t.visibility||'collapse'===t.visibility||parseFloat(t.opacity)<.01)return!1;let n=e.parentElement;for(;n;){const e=getComputedStyle(n);if('none'===e.display||'hidden'===e.visibility||'collapse'===e.visibility||parseFloat(e.opacity)<.01)return!1;n=n.parentElement}const o=e.getBoundingClientRect();if(0===o.width||0===o.height)return!1;const i=window.innerHeight||document.documentElement.clientHeight,r=window.innerWidth||document.documentElement.clientWidth;return o.bottom>0&&o.right>0&&o.top<i&&o.left<r},r=e=>{const t=Date.now();t-o<i||l(e)&&(o=t,e.click())},a=e=>{t&&!n.has(e)&&(n.add(e),t.observe(e))},s=()=>{c().forEach((e=>{a(e),r(e)}))};t=new IntersectionObserver((e=>{for(const t of e)t.isIntersecting&&r(t.target)}),{threshold:[0,.01,.1,.5,1]});new MutationObserver(s).observe(document.documentElement,{childList:!0,subtree:!0,attributes:!0,attributeFilter:['style','class','hidden','aria-hidden']}),window.addEventListener('scroll',s,!0),window.addEventListener('resize',s,!0),setInterval(s,400),s()})();
```

---

## Chrome “Snippets” (runs on demand, no pasting each time)

1. DevTools → **Sources** → left sidebar **Snippets** → **+ New snippet**.
2. Name it `auto-resume-upload`.
3. Paste the main snippet and press **Ctrl/Cmd+Enter** to run whenever you need it.

---

## Configuration

* Change the selector by editing `targetSel` at the top:

  ```
  const targetSel = 'button.blue_button.font14.js-uploader-resume_upload'
  ```
* If your page needs a slower cadence, increase `cooldown` (ms).

---

## FAQ

**Does this keep working if the button is added later?**
Yes. A `MutationObserver` and an `IntersectionObserver` track elements added/hidden/shown.

**Is it site-specific?**
The default selector targets a common “Resume Uploading” button. Update `targetSel` for different pages.

---

## Contributing

Issues and PRs welcome! Please keep the snippet dependency-free, tiny, and runnable from the console.

## License

MIT
That’s it—once you paste the two files (`auto-resume-upload.js` and `README.md`) your repo is share-ready.
```
