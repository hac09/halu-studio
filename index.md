---
layout: default
---

モバイルアプリケーションの開発・提供を行っています。

## アプリ一覧

<div class="app-grid">

<div class="app-card" data-release="2026-07-01" data-updated="2026-12-21">
  <h3 class="app-name-top">ここおる</h3>
  <a href="https://apps.apple.com/jp/app/id6758395458" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/cocoiru-icon.png' | relative_url }}" alt="ここおる">
    </div>
  </a>
  <h3 class="app-name">ここおる</h3>
  <p class="app-desc">離れた家族の安否をボタンひとつで確認できる見守りアプリ</p>
</div>

<div class="app-card" data-release="2025-12-25" data-updated="2026-10-12">
  <h3 class="app-name-top">TravelLogger</h3>
  <a href="https://apps.apple.com/jp/app/id6756373455" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/travellogger-icon.png' | relative_url }}" alt="TravelLogger">
    </div>
  </a>
  <h3 class="app-name">TravelLogger</h3>
  <p class="app-desc">GPS位置情報で移動ルートを自動記録する旅行ログアプリ</p>
</div>

<div class="app-card" data-release="2026-01-04" data-updated="2026-11-01">
  <h3 class="app-name-top">出退勤記録</h3>
  <a href="https://apps.apple.com/jp/app/id6756882518" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/attendance-icon.png' | relative_url }}" alt="出退勤記録">
    </div>
  </a>
  <h3 class="app-name">出退勤記録</h3>
  <p class="app-desc">シンプルで使いやすい出退勤管理アプリ</p>
</div>

<div class="app-card" data-release="2026-01-04" data-updated="2026-01-11">
  <h3 class="app-name-top">書類スキャナー</h3>
  <a href="https://apps.apple.com/jp/app/id6757141066" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/scanner-icon.png' | relative_url }}" alt="書類スキャナー">
    </div>
  </a>
  <h3 class="app-name">書類スキャナー</h3>
  <p class="app-desc">カメラで撮影した書類をPDF化するスキャナーアプリ</p>
</div>

<div class="app-card" data-release="2026-01-04" data-updated="2026-02-08">
  <h3 class="app-name-top">割勘マスター</h3>
  <a href="https://apps.apple.com/jp/app/id6756515582" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/divvy-icon.png' | relative_url }}" alt="割勘マスター">
    </div>
  </a>
  <h3 class="app-name">割勘マスター</h3>
  <p class="app-desc">シンプルで使いやすい割勘計算アプリ</p>
</div>

<div class="app-card" data-release="2026-11-30" data-updated="2026-12-03">
  <h3 class="app-name-top">GlucoOverlay</h3>
  <a href="https://apps.apple.com/jp/app/id6824004067" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/glucooverlay-icon.png' | relative_url }}" alt="GlucoOverlay">
    </div>
  </a>
  <h3 class="app-name">GlucoOverlay</h3>
  <p class="app-desc">FreeStyleリブレやDexcomの血糖値を、食事・運動・インスリンの記録と重ねて振り返るアプリ</p>
</div>

<div class="app-card" data-release="2026-12-19" data-updated="2026-12-24">
  <h3 class="app-name-top">ドライブCROSS</h3>
  <a href="https://apps.apple.com/jp/app/id6820070395" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/drivecross-icon.png' | relative_url }}" alt="ドライブCROSS">
    </div>
  </a>
  <h3 class="app-name">ドライブCROSS</h3>
  <p class="app-desc">ドライブのルートを記録して、道ですれ違う人との「クロス」を楽しめるドライブアプリ</p>
</div>

<div class="app-card" data-release="2026-11-04" data-updated="2026-11-04">
  <h3 class="app-name-top">焚き火日和</h3>
  <a href="https://apps.apple.com/jp/app/id6823945469" class="app-icon-link" target="_blank">
    <div class="app-icon">
      <img src="{{ '/assets/images/takibi-icon.png' | relative_url }}" alt="焚き火日和">
    </div>
  </a>
  <h3 class="app-name">焚き火日和</h3>
  <p class="app-desc">星空の下で小さな焚き火を育てて眺める、のんびり焚き火アプリ</p>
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

<p class="legal-links" style="text-align: center; margin-top: 48px;">
  <a href="./privacy.html">プライバシーポリシー</a>　・　<a href="./terms.html">利用規約</a>　・　<a href="./tokushoho.html">特定商取引法に基づく表記</a>
</p>
