---
layout: default
---

<h2 class="sec">アプリ一覧</h2>

<div class="app-grid">

<div class="app-card" data-release="2026-07-01" data-updated="2026-12-21">
<a class="app-link" href="https://apps.apple.com/jp/app/id6758395458" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/cocoiru-icon.png' | relative_url }}" alt="ここおる">
<div class="app-body">
<h3 class="app-name">ここおる</h3>
<p class="app-desc">離れた家族の安否をボタンひとつで確認できる見守りアプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2025-12-25" data-updated="2026-10-12">
<a class="app-link" href="https://apps.apple.com/jp/app/id6756373455" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/travellogger-icon.png' | relative_url }}" alt="TravelLogger">
<div class="app-body">
<h3 class="app-name">TravelLogger</h3>
<p class="app-desc">GPS位置情報で移動ルートを自動記録する旅行ログアプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-01-04" data-updated="2026-11-01">
<a class="app-link" href="https://apps.apple.com/jp/app/id6756882518" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/attendance-icon.png' | relative_url }}" alt="出退勤記録">
<div class="app-body">
<h3 class="app-name">出退勤記録</h3>
<p class="app-desc">シンプルで使いやすい出退勤管理アプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-01-04" data-updated="2026-01-11">
<a class="app-link" href="https://apps.apple.com/jp/app/id6757141066" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/scanner-icon.png' | relative_url }}" alt="書類スキャナー">
<div class="app-body">
<h3 class="app-name">書類スキャナー</h3>
<p class="app-desc">カメラで撮影した書類をPDF化するスキャナーアプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-01-04" data-updated="2026-02-08">
<a class="app-link" href="https://apps.apple.com/jp/app/id6756515582" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/divvy-icon.png' | relative_url }}" alt="割勘マスター">
<div class="app-body">
<h3 class="app-name">割勘マスター</h3>
<p class="app-desc">シンプルで使いやすい割勘計算アプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-11-30" data-updated="2026-12-03">
<a class="app-link" href="https://apps.apple.com/jp/app/id6824004067" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/glucooverlay-icon.png' | relative_url }}" alt="GlucoOverlay">
<div class="app-body">
<h3 class="app-name">GlucoOverlay</h3>
<p class="app-desc">FreeStyleリブレやDexcomの血糖値を、食事・運動・インスリンの記録と重ねて振り返るアプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-12-19" data-updated="2026-12-24">
<a class="app-link" href="https://apps.apple.com/jp/app/id6820070395" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/drivecross-icon.png' | relative_url }}" alt="ドライブCROSS">
<div class="app-body">
<h3 class="app-name">ドライブCROSS</h3>
<p class="app-desc">ドライブのルートを記録して、道ですれ違う人との「クロス」を楽しめるドライブアプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>
<div class="app-card" data-release="2026-11-04" data-updated="2026-11-04">
<a class="app-link" href="https://apps.apple.com/jp/app/id6823945469" target="_blank" rel="noopener">
<img class="app-icon" src="{{ '/assets/images/takibi-icon.png' | relative_url }}" alt="焚き火日和">
<div class="app-body">
<h3 class="app-name">焚き火日和</h3>
<p class="app-desc">星空の下で小さな焚き火を育てて眺める、のんびり焚き火アプリ</p>
<span class="store">App Storeで見る ›</span>
</div>
</a>
</div>

</div>

<script>
// NEW（リリースから30日以内、30日たつと自動で外れる）を最上段に、
// それ以外は最後にアップデートした順に並べる（同じ日は今の並びのまま）
(function () {
  var now = Date.now(), day = 86400000;
  var grid = document.querySelector('.app-grid');
  Array.prototype.slice.call(grid.querySelectorAll('.app-card[data-release]'))
    .map(function (c, i) {
      var r = Date.parse(c.getAttribute('data-release') + 'T00:00:00+09:00');
      var isNew = !isNaN(r) && now - r >= 0 && now - r < 30 * day;
      if (isNew) {
        var b = document.createElement('span');
        b.className = 'new-badge';
        b.textContent = 'NEW';
        c.appendChild(b);
      }
      return { c: c, i: i, n: isNew ? 1 : 0, d: c.getAttribute('data-updated') || c.getAttribute('data-release') };
    })
    .sort(function (a, b) {
      if (a.n !== b.n) return b.n - a.n;
      return a.d < b.d ? 1 : a.d > b.d ? -1 : a.i - b.i;
    })
    .forEach(function (x) { grid.appendChild(x.c); });
})();
</script>

<nav class="legal"><a href="./privacy.html">プライバシーポリシー</a><a href="./terms.html">利用規約</a><a href="./tokushoho.html">特定商取引法に基づく表記</a></nav>
