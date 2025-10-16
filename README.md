# warinasia-website
It is a clothing brand in which every type of dress is designed with embroidery touch of every tradition or state
/* src/index.css - minimal styling for Warinasia demo */
:root{
  --gold: #b98a2e;
  --muted: #666;
  --bg: #fffaf6;
  --card: #ffffff;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  background: linear-gradient(180deg, #fff 0%, #fffaf6 100%);
  color: #111;
}
.container { max-width: 1100px; margin: 0 auto; padding: 20px; }
.header {
  display:flex; justify-content:space-between; align-items:center; gap:16px;
  padding:10px 0;
}
.brand {
  display:flex; align-items:center; gap:12px;
}
.brand .logo {
  width:56px; height:56px; border-radius:50%;
  background: radial-gradient(circle at 30% 20%, #ffd27b, var(--gold));
  display:flex; align-items:center; justify-content:center;
  font-weight:700; font-family: serif; font-size:22px; color:#111;
  box-shadow:0 3px 8px rgba(0,0,0,0.12);
}
.nav a { margin-left:16px; text-decoration:none; color:#222; font-weight:600; }
.hero { display:flex; gap:24px; align-items:center; margin:24px 0; }
.hero .left { flex:1; }
.hero h1 { font-size:34px; margin:0 0 8px; }
.hero p { margin:0 0 16px; color:var(--muted); }
.btn { background:#111; color:#fff; padding:10px 14px; border-radius:8px; text-decoration:none; display:inline-block; }
.grid { display:grid; gap:16px; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }

/* Card + badge */
.card { position:relative; background:var(--card); border-radius:12px; overflow:hidden; box-shadow:0 6px 18px rgba(12,12,12,0.06); }
.card .imgwrap { height:220px; display:flex; align-items:flex-end; padding:14px; background-size:cover; background-position:center; }
.w-badge {
  position:absolute; top:12px; right:12px;
  width:44px; height:44px; border-radius:50%;
  background:linear-gradient(180deg,#fff3d6, #fde4a6); 
  display:flex; align-items:center; justify-content:center;
  font-family:serif; font-weight:700; color:#2b2b2b; box-shadow:0 4px 10px rgba(0,0,0,0.12);
  border:1px solid rgba(0,0,0,0.06);
}
/* content area */
.card .content { padding:12px 14px; }
.card .title { font-weight:700; margin-bottom:6px; }
.card .meta { color:var(--muted); font-size:13px; margin-bottom:8px; }

/* collections layout */
.sectionTitle { font-size:20px; font-weight:700; margin:10px 0 8px; }
.subtitle { color:var(--muted); font-size:14px; margin-bottom:12px; }

/* prebook form */
.prebookWrap { display:flex; gap:16px; align-items:flex-start; margin-top:18px; flex-wrap:wrap; }
.form { background:#fff; padding:14px; border-radius:10px; box-shadow:0 6px 18px rgba(12,12,12,0.04); width:360px; }
.form label { display:block; font-size:13px; margin-bottom:8px; color:#333; }
.form input, .form select, .form textarea { width:100%; padding:8px 10px; margin-top:6px; border-radius:8px; border:1px solid #e6e6e6; font-size:14px; }
.smallNote { font-size:12px; color:var(--muted); margin-top:8px; }

/* footer */
.footer { margin-top:28px; padding:18px 0; border-top:1px solid #f0e9e0; display:flex; justify-content:space-between; color:var(--muted); font-size:13px; }
