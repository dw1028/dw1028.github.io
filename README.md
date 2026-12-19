# dw1028.github.io

<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Personal Archive</title>

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #f6f6f3;
      color: #171816;
      font-family: Arial, "Noto Sans KR", sans-serif;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .wrap {
      width: min(1120px, calc(100% - 64px));
      margin: auto;
    }

    header {
      height: 82px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid #d9dad4;
    }

    .brand {
      font-size: 13px;
      font-weight: bold;
      letter-spacing: 3px;
    }

    nav {
      display: flex;
      gap: 30px;
      font-size: 11px;
      letter-spacing: 2px;
      color: #777a73;
    }

    .hero {
      padding: 110px 0 90px;
      display: grid;
      grid-template-columns: 1fr 230px;
      gap: 40px;
      align-items: end;
    }

    .eyebrow {
      font-size: 10px;
      letter-spacing: 3px;
      color: #777a73;
      margin-bottom: 25px;
    }

    h1 {
      font-size: clamp(48px, 8vw, 96px);
      line-height: .95;
      letter-spacing: -6px;
      font-weight: 600;
    }

    .hero-note {
      font-size: 13px;
      line-height: 2;
      color: #777a73;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      border-top: 1px solid #171816;
      padding: 20px 0;
    }

    .section-head h2 {
      font-size: 12px;
      letter-spacing: 2px;
    }

    .section-head span {
      font-size: 10px;
      color: #777a73;
    }

    .file-card {
      background: white;
      border: 1px solid #d9dad4;
      padding: 28px;
    }

    .file-type {
      font-size: 10px;
      letter-spacing: 2px;
      color: #777a73;
    }

    .file-title {
      font-size: 22px;
      margin: 12px 0 8px;
    }

    .file-desc {
      font-size: 12px;
      color: #777a73;
      line-height: 1.8;
    }

    .actions {
      display: flex;
      gap: 10px;
      margin: 25px 0;
      flex-wrap: wrap;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 14px 20px;
      border: 1px solid #171816;
      font-size: 11px;
      transition: .2s;
    }

    .btn.primary {
      background: #171816;
      color: white;
    }

    .btn:hover {
      background: #a5ad91;
      color: #171816;
      border-color: #a5ad91;
    }

    .preview {
      width: 100%;
      height: 680px;
      border: 1px solid #d9dad4;
      display: block;
    }

    .preview-note {
      margin-top: 15px;
      font-size: 11px;
      color: #777a73;
      line-height: 1.7;
    }

    footer {
      margin-top: 100px;
      padding: 25px 0 35px;
      border-top: 1px solid #d9dad4;
      display: flex;
      justify-content: space-between;
      font-size: 10px;
      letter-spacing: 1px;
      color: #777a73;
    }

    @media (max-width: 700px) {
      .wrap {
        width: calc(100% - 36px);
      }

      header {
        height: 68px;
      }

      nav {
        gap: 12px;
        font-size: 9px;
      }

      .hero {
        padding: 75px 0;
        grid-template-columns: 1fr;
      }

      h1 {
        letter-spacing: -3px;
      }

      .preview {
        height: 540px;
      }

      .file-card {
        padding: 20px;
      }

      footer {
        flex-direction: column;
        gap: 15px;
      }
    }
  </style>
</head>

<body>

  <header class="wrap">
    <a class="brand" href="#">YOUR ARCHIVE</a>

    <nav>
      <a href="#">HOME</a>
      <a href="#document">DOCUMENT</a>
      <a href="#about">ABOUT</a>
    </nav>
  </header>

  <main class="wrap">

    <section class="hero" id="about">

      <div>
        <div class="eyebrow">
          PERSONAL DOCUMENT ARCHIVE / 2026
        </div>

        <h1>
          A place<br>
          for ideas.
        </h1>
      </div>

      <p class="hero-note">
        김도원의 아카이브입니다.<br>
        아래에서 문서를 열람하거나 다운로드할 수 있습니다.
      </p>

    </section>

    <section id="document">

      <div class="section-head">
        <h2>SELECTED DOCUMENT</h2>
        <span>01 / FILE</span>
      </div>

      <div class="file-card">

        <div class="file-type">
          GOOGLE DRIVE · SHARED FILE
        </div>

        <div class="file-title">
          Project Document
        </div>

        <div class="file-desc">
          빅데이터와 분석 연구보고서
        </div>

        <div class="actions">

          <!-- 다운로드 버튼 -->
          <a
            class="btn primary"
            href="https://drive.google.com/uc?export=download&id=1yp5XWo3PO1I1T5PCw3p-9ux7rOisL6-Bm"
            target="_blank">
            DOWNLOAD ↗
          </a>

          <!-- 구글 드라이브 열기 -->
          <a
            class="btn"
            href="https://drive.google.com/file/d/1yp5XWo3PO1I1T5PCw3p-9ux7rOisL6-Bm/view"
            target="_blank">
            OPEN IN DRIVE ↗
          </a>

        </div>

        <!-- 홈페이지 내부 미리보기 -->
        <iframe
          class="preview"
          src="https://drive.google.com/file/d/1yp5XWo3POI1T5PCw3p-9ux7rOisL6-Bm/view?usp=drive_link"
          title="Google Drive document preview">
        </iframe>

        <p class="preview-note">
          미리보기가 표시되지 않으면 Google Drive에서
          공유 권한을 '링크가 있는 모든 사용자'로 설정해 주세요.
        </p>

      </div>

    </section>

  </main>

  <footer class="wrap">
    <span>© 2026 YOUR NAME. ALL RIGHTS RESERVED.</span>
    <span>DESIGNED AS A PERSONAL ARCHIVE</span>
  </footer>

</body>
</html>
