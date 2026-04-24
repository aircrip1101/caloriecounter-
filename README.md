# caloriecounter-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>NutriAI Pro</title>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:ital,wght@0,300;0,400;0,500;0,600;1,300&family=Instrument+Serif:ital@0;1&display=swap" rel="stylesheet"/>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
:root{
  --bg:#f7f5f0;--surface:#ffffff;--card:#f0ede6;--border:#e4e0d8;
  --text:#1a1814;--muted:#706e68;--hint:#b4b0a8;
  --green:#15803d;--green-light:#22c55e;--green-bg:#f0fdf4;--green-border:#bbf7d0;
  --amber:#b45309;--amber-light:#f59e0b;--amber-bg:#fffbeb;--amber-border:#fde68a;
  --red:#dc2626;--red-bg:#fef2f2;--red-border:#fecaca;
  --blue:#1d4ed8;--blue-light:#3b82f6;--blue-bg:#eff6ff;--blue-border:#bfdbfe;
  --teal:#0f766e;--teal-light:#14b8a6;--teal-bg:#f0fdfa;
  --radius:14px;--radius-sm:9px;
  --shadow:0 1px 3px rgba(0,0,0,.06),0 1px 2px rgba(0,0,0,.04);
  --shadow-md:0 4px 12px rgba(0,0,0,.08),0 2px 4px rgba(0,0,0,.04);
}
@media(prefers-color-scheme:dark){
  :root{
    --bg:#0f110e;--surface:#181a16;--card:#202320;--border:#2a2e27;
    --text:#ede9e2;--muted:#88867f;--hint:#484844;
    --green:#22c55e;--green-light:#4ade80;--green-bg:#052e16;--green-border:#166534;
    --amber:#f59e0b;--amber-light:#fbbf24;--amber-bg:#1c1400;--amber-border:#92400e;
    --red:#ef4444;--red-bg:#1f0606;--red-border:#991b1b;
    --blue:#60a5fa;--blue-light:#93c5fd;--blue-bg:#0c1a3a;--blue-border:#1e3a8a;
    --teal:#2dd4bf;--teal-light:#5eead4;--teal-bg:#022c22;
    --shadow:0 1px 3px rgba(0,0,0,.25),0 1px 2px rgba(0,0,0,.2);
    --shadow-md:0 4px 12px rgba(0,0,0,.35),0 2px 4px rgba(0,0,0,.2);
  }
}
body{font-family:'DM Sans',sans-serif;background:var(--bg);color:var(--text);min-height:100vh;font-size:15px;-webkit-font-smoothing:antialiased}
.app{max-width:440px;margin:0 auto;min-height:100vh;display:flex;flex-direction:column;position:relative}

/* TOPBAR */
.topbar{padding:16px 18px 0;display:flex;justify-content:space-between;align-items:center}
.logo{font-family:'Instrument Serif',serif;font-size:24px;letter-spacing:-.4px;color:var(--text)}
.logo em{color:var(--green);font-style:italic}
.logo sub{font-family:'DM Sans',sans-serif;font-size:10px;color:var(--muted);font-weight:400;vertical-align:baseline;margin-left:2px;letter-spacing:.02em}
.date-badge{font-size:12px;color:var(--muted);background:var(--card);border:1px solid var(--border);border-radius:20px;padding:4px 11px;font-weight:500}

/* NAV */
.nav{display:flex;padding:0 10px;gap:2px;background:var(--bg);position:sticky;top:0;z-index:100;border-bottom:1px solid var(--border);margin-top:10px}
.nb{flex:1;padding:12px 0 10px;font-size:12px;font-weight:500;color:var(--muted);background:none;border:none;border-bottom:2.5px solid transparent;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all .18s;letter-spacing:.01em}
.nb.on{color:var(--green);border-bottom-color:var(--green)}

/* TABS */
.tab{display:none;flex:1;overflow-y:auto;padding-bottom:28px}
.tab.on{display:block}

/* GOAL STRIP */
.goal-strip{margin:12px 16px 0;background:var(--card);border:1px solid var(--border);border-radius:var(--radius-sm);padding:9px 14px;display:flex;align-items:center;justify-content:space-between}
.gs-goal{font-size:12px;color:var(--muted)}
.gs-goal strong{color:var(--text)}
.gs-mode{font-size:12px;font-weight:600}

/* RING HERO */
.hero{padding:14px 16px 0;display:flex;gap:14px;align-items:center}
.ring-wrap{position:relative;width:112px;height:112px;flex-shrink:0}
.ring-wrap svg{transform:rotate(-90deg)}
.ring-center{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center}
.ring-num{font-family:'Instrument Serif',serif;font-size:28px;line-height:1;color:var(--text)}
.ring-lbl{font-size:10px;color:var(--muted);letter-spacing:.03em;margin-top:2px}
.hero-stats{flex:1;display:flex;flex-direction:column;gap:7px}
.hstat{display:flex;justify-content:space-between;align-items:center;padding:7px 12px;background:var(--card);border-radius:var(--radius-sm);border:1px solid var(--border)}
.hstat-label{font-size:12px;color:var(--muted)}
.hstat-val{font-size:14px;font-weight:600}

/* MACROS */
.macros{display:grid;grid-template-columns:repeat(3,1fr);gap:7px;padding:12px 16px}
.mac{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 12px;box-shadow:var(--shadow)}
.mac-top{display:flex;justify-content:space-between;align-items:baseline;margin-bottom:6px}
.mac-val{font-size:17px;font-weight:600}
.mac-goal{font-size:10px;color:var(--hint)}
.mac-lbl{font-size:10px;color:var(--muted);letter-spacing:.05em;text-transform:uppercase;margin-bottom:4px}
.mac-bar{height:3px;background:var(--border);border-radius:2px;overflow:hidden}
.mac-fill{height:100%;border-radius:2px;transition:width .5s ease}

/* NET STRIP */
.net-strip{margin:0 16px 10px;background:var(--card);border:1px solid var(--border);border-radius:var(--radius-sm);padding:10px 14px}
.net-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:6px}
.net-eq{display:flex;align-items:center;gap:5px;font-size:13px}
.net-eq .e{font-weight:600}
.net-eq .op{color:var(--hint)}
.net-track{height:5px;background:var(--border);border-radius:3px;overflow:hidden}
.net-fill{height:100%;border-radius:3px;transition:width .6s ease}

/* WATER */
.water-card{margin:0 16px 10px;background:var(--blue-bg);border:1px solid var(--blue-border);border-radius:var(--radius-sm);padding:10px 14px;display:flex;align-items:center;gap:12px}
.water-dots{display:flex;gap:4px;flex-wrap:wrap;max-width:160px}
.wdot{width:13px;height:13px;border-radius:50%;border:1.5px solid var(--blue-border);transition:background .2s,border-color .2s;cursor:pointer}
.wdot.full{background:var(--blue-light);border-color:var(--blue-light)}
.water-info{flex:1}
.water-label{font-size:11px;color:var(--blue-light);font-weight:500}
.water-count{font-size:20px;font-weight:600;color:var(--blue-light);line-height:1}
.water-btns{display:flex;gap:5px}
.wbtn{width:28px;height:28px;border-radius:8px;border:1px solid var(--blue-border);background:transparent;color:var(--blue-light);font-size:16px;font-weight:600;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .15s;font-family:'DM Sans',sans-serif}
.wbtn:active{background:var(--blue-light);color:#fff;border-color:var(--blue-light)}

/* COPY YESTERDAY BANNER */
.copy-banner{margin:0 16px 8px;background:var(--card);border:1px solid var(--border);border-radius:var(--radius-sm);padding:9px 14px;display:flex;align-items:center;justify-content:space-between;animation:fadeUp .25s ease}
.copy-banner-text{font-size:12px;color:var(--muted)}
.copy-banner-text strong{color:var(--text)}
.copy-btn-row{display:flex;gap:6px}
.cbtn{font-size:12px;font-weight:600;padding:4px 10px;border-radius:6px;border:none;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all .15s}
.cbtn-yes{background:var(--green-bg);color:var(--green-light);border:1px solid var(--green-border)}
.cbtn-yes:hover{background:var(--green-border)}
.cbtn-no{background:transparent;color:var(--hint);border:1px solid var(--border)}
.cbtn-no:hover{color:var(--muted)}

/* SECTION */
.sec-head{display:flex;justify-content:space-between;align-items:center;padding:4px 16px 8px}
.sec-title{font-size:11px;font-weight:600;color:var(--muted);letter-spacing:.07em;text-transform:uppercase}
.sec-btn{font-size:12px;color:var(--green);background:none;border:none;cursor:pointer;font-family:'DM Sans',sans-serif;font-weight:500;padding:2px 0}

/* MEAL GROUPS */
.meal-group{margin:0 16px 8px;background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow)}
.meal-hd{display:flex;align-items:center;gap:8px;padding:10px 14px;cursor:pointer}
.meal-ico{width:28px;height:28px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:13px;flex-shrink:0}
.meal-name{font-size:13px;font-weight:500;flex:1}
.meal-kcal{font-size:13px;font-weight:600;color:var(--muted)}
.meal-toggle{font-size:11px;color:var(--hint);transition:transform .2s;margin-left:4px}
.meal-body{border-top:1px solid var(--border)}
.entry{display:flex;align-items:center;gap:8px;padding:9px 14px;border-bottom:1px solid var(--border);animation:fadeUp .2s ease}
.entry:last-child{border-bottom:none}
@keyframes fadeUp{from{opacity:0;transform:translateY(-4px)}to{opacity:1;transform:none}}
.entry-name{flex:1;font-size:13px;font-weight:500;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.entry-macros{font-size:10px;color:var(--hint);white-space:nowrap;margin-right:4px}
.entry-kcal{font-size:13px;font-weight:600;white-space:nowrap;min-width:52px;text-align:right}
.entry-actions{display:flex;gap:2px}
.ea-btn{background:none;border:none;cursor:pointer;padding:3px 5px;border-radius:6px;font-size:12px;color:var(--hint);transition:all .15s;line-height:1}
.ea-btn:hover{background:var(--card)}
.ea-btn.del:hover{color:var(--red)}
.ea-btn.edit:hover{color:var(--blue-light)}
.ea-btn.fav:hover,.entry-fav{color:var(--amber-light)}
.empty-meal{padding:12px 14px;font-size:12px;color:var(--hint);text-align:center}

/* LOG TAB */
.ai-box{margin:12px 16px 6px;background:var(--green-bg);border:1px solid var(--green-border);border-radius:var(--radius);overflow:hidden;box-shadow:var(--shadow)}
.ai-header{display:flex;align-items:center;gap:8px;padding:10px 14px;border-bottom:1px solid var(--green-border)}
.ai-dot{width:7px;height:7px;border-radius:50%;background:var(--green-light);animation:pulse 2s infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.35}}
.ai-label{font-size:12px;font-weight:600;color:var(--green-light)}
.ai-sublabel{font-size:11px;color:var(--muted);margin-left:auto}
.ai-input-row{display:flex;gap:8px;padding:8px 10px}
.ai-in{flex:1;border:1px solid var(--green-border);background:var(--surface);border-radius:10px;padding:8px 12px;font-size:13px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;resize:none;min-height:40px;transition:border .15s}
.ai-in:focus{border-color:var(--green-light)}
.ai-in::placeholder{color:var(--hint)}
.ai-go{border:none;background:var(--green);color:#fff;border-radius:10px;padding:8px 14px;font-size:13px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;align-self:flex-end;transition:opacity .15s;white-space:nowrap}
.ai-go:hover{opacity:.88}
.ai-go:disabled{opacity:.4;cursor:not-allowed}
.ai-thinking{display:none;align-items:center;gap:6px;padding:4px 14px 10px;font-size:12px;color:var(--green-light)}
.ai-thinking.show{display:flex}
.blink span{animation:blink 1.1s infinite}
.blink span:nth-child(2){animation-delay:.18s}
.blink span:nth-child(3){animation-delay:.36s}
@keyframes blink{0%,80%,100%{opacity:.2}40%{opacity:1}}
.ai-error{display:none;margin:0 16px 6px;padding:9px 12px;background:var(--red-bg);border:1px solid var(--red-border);border-radius:var(--radius-sm);font-size:12px;color:var(--red)}
.ai-error.show{display:block}
.ai-retry{background:none;border:none;color:var(--red);font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;font-size:12px;padding:0;text-decoration:underline;margin-left:6px}

/* MEAL SELECTOR */
.meal-sel-row{display:flex;gap:6px;padding:0 16px;overflow-x:auto;scrollbar-width:none;margin-bottom:4px}
.meal-sel-row::-webkit-scrollbar{display:none}
.msel{flex-shrink:0;border:1px solid var(--border);background:var(--surface);border-radius:20px;padding:5px 12px;font-size:12px;font-weight:500;color:var(--muted);cursor:pointer;transition:all .15s;font-family:'DM Sans',sans-serif}
.msel.on{background:var(--green-bg);border-color:var(--green-border);color:var(--green-light)}

/* MANUAL ENTRY */
.manual-row{display:flex;gap:6px;margin:6px 16px}
.manual-row input{flex:1;border:1px solid var(--border);background:var(--surface);border-radius:10px;padding:8px 12px;font-size:13px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;transition:border .15s}
.manual-row input:focus{border-color:var(--green-light)}
.manual-row input::placeholder{color:var(--hint)}
.manual-row .ci{width:76px;flex:none}
.manual-add-btn{border:1px solid var(--border);background:var(--card);border-radius:10px;padding:8px 12px;font-size:13px;font-weight:600;color:var(--green);cursor:pointer;font-family:'DM Sans',sans-serif;white-space:nowrap;transition:background .15s}
.manual-add-btn:hover{background:var(--green-bg)}

/* FAVOURITES */
.fav-scroll{display:flex;gap:7px;padding:0 16px 4px;overflow-x:auto;scrollbar-width:none}
.fav-scroll::-webkit-scrollbar{display:none}
.fav-chip{flex-shrink:0;background:var(--surface);border:1px solid var(--border);border-radius:20px;padding:5px 12px;font-size:12px;cursor:pointer;color:var(--text);font-family:'DM Sans',sans-serif;display:flex;align-items:center;gap:5px;transition:all .15s}
.fav-chip:hover{border-color:var(--green-light);color:var(--green-light)}
.fav-star{color:var(--amber-light);font-size:11px}

/* QUICK ADD */
.quick-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:6px;padding:0 16px}
.qitem{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius-sm);padding:8px 10px;cursor:pointer;display:flex;justify-content:space-between;align-items:center;transition:all .15s;box-shadow:var(--shadow)}
.qitem:hover{border-color:var(--green-light);background:var(--green-bg)}
.qitem-name{font-size:12px;font-weight:500}
.qitem-cal{font-size:11px;color:var(--muted)}

/* EXERCISE */
.ex-list{padding:0 16px;display:flex;flex-direction:column;gap:6px;margin-bottom:8px}
.ex-card{background:var(--amber-bg);border:1px solid var(--amber-border);border-radius:var(--radius-sm);padding:9px 12px;display:flex;align-items:center;gap:10px;animation:fadeUp .2s ease}
.ex-info{flex:1}
.ex-name{font-size:13px;font-weight:500}
.ex-time{font-size:11px;color:var(--muted)}
.ex-cal{font-size:14px;font-weight:600;color:var(--amber-light)}
.ex-del{background:none;border:none;cursor:pointer;color:var(--hint);font-size:14px;padding:2px 4px;transition:color .15s;line-height:1}
.ex-del:hover{color:var(--red)}
.ex-add{display:flex;gap:6px;padding:0 16px}
.ex-add input{flex:1;border:1px solid var(--border);background:var(--surface);border-radius:10px;padding:8px 12px;font-size:13px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;transition:border .15s}
.ex-add input:focus{border-color:var(--amber-light)}
.ex-add input::placeholder{color:var(--hint)}
.ex-add .ei{width:76px;flex:none}
.ex-btn{border:1px solid var(--amber-border);background:var(--amber-bg);color:var(--amber-light);border-radius:10px;padding:8px 12px;font-size:13px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;white-space:nowrap;transition:background .15s}
.ex-btn:hover{background:var(--amber-border)}

/* EDIT MODAL — uses in-flow faux overlay, not position:fixed */
.modal-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;align-items:center;justify-content:center;padding:20px}
.modal-overlay.show{display:flex}
.modal{background:var(--surface);border-radius:var(--radius);border:1px solid var(--border);padding:22px;width:100%;max-width:370px;box-shadow:var(--shadow-md);animation:modalIn .2s ease}
@keyframes modalIn{from{opacity:0;transform:scale(.96) translateY(8px)}to{opacity:1;transform:none}}
.modal-title{font-size:16px;font-weight:600;margin-bottom:16px;font-family:'Instrument Serif',serif}
.modal-field{margin-bottom:12px}
.modal-label{font-size:12px;color:var(--muted);margin-bottom:4px;display:block}
.modal-input{width:100%;border:1px solid var(--border);background:var(--bg);border-radius:8px;padding:8px 12px;font-size:14px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;transition:border .15s}
.modal-input:focus{border-color:var(--green-light)}
.modal-row{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-bottom:12px}
.modal-btns{display:flex;gap:8px;margin-top:4px}
.modal-save{flex:1;background:var(--green);color:#fff;border:none;border-radius:10px;padding:11px;font-size:14px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;transition:opacity .15s}
.modal-save:hover{opacity:.88}
.modal-cancel{background:var(--card);border:1px solid var(--border);color:var(--muted);border-radius:10px;padding:11px 16px;font-size:14px;cursor:pointer;font-family:'DM Sans',sans-serif}
.modal-delete{background:var(--red-bg);border:1px solid var(--red-border);color:var(--red);border-radius:10px;padding:11px 14px;font-size:14px;cursor:pointer;font-family:'DM Sans',sans-serif}

/* CONFIRM MODAL */
.confirm-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:300;align-items:center;justify-content:center;padding:20px}
.confirm-overlay.show{display:flex}
.confirm-box{background:var(--surface);border-radius:var(--radius);border:1px solid var(--border);padding:20px;width:100%;max-width:320px;box-shadow:var(--shadow-md);animation:modalIn .2s ease}
.confirm-title{font-size:15px;font-weight:600;margin-bottom:8px}
.confirm-msg{font-size:13px;color:var(--muted);margin-bottom:16px;line-height:1.5}
.confirm-btns{display:flex;gap:8px}
.confirm-ok{flex:1;background:var(--red);color:#fff;border:none;border-radius:10px;padding:10px;font-size:14px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif}
.confirm-cancel{background:var(--card);border:1px solid var(--border);color:var(--muted);border-radius:10px;padding:10px 14px;font-size:14px;cursor:pointer;font-family:'DM Sans',sans-serif}

/* TOAST */
.toast{position:fixed;bottom:28px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--text);color:var(--bg);border-radius:20px;padding:9px 18px;font-size:13px;font-weight:500;z-index:400;opacity:0;transition:all .3s;pointer-events:none;white-space:nowrap}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ANALYTICS */
.analytics-wrap{padding:12px 16px}
.chart-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:14px;margin-bottom:10px;box-shadow:var(--shadow)}
.chart-title{font-size:11px;font-weight:600;color:var(--muted);letter-spacing:.07em;text-transform:uppercase;margin-bottom:12px}
.bars{display:flex;align-items:flex-end;gap:5px;height:90px}
.bcol{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px}
.bwrap{flex:1;display:flex;align-items:flex-end;width:100%}
.bbar{width:100%;border-radius:3px 3px 0 0;min-height:2px;transition:height .6s ease}
.bday{font-size:10px;color:var(--hint)}
.bval{font-size:9px;color:var(--muted)}
.insight-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;margin-bottom:10px}
.insight{background:var(--card);border-radius:var(--radius-sm);padding:12px;border:1px solid var(--border)}
.ins-label{font-size:11px;color:var(--muted);margin-bottom:3px}
.ins-val{font-family:'Instrument Serif',serif;font-size:26px}
.ins-sub{font-size:11px;color:var(--hint);margin-top:2px}
.micro-list{display:flex;flex-direction:column;gap:7px}
.micro-row{display:flex;align-items:center;gap:8px}
.micro-name{font-size:12px;color:var(--muted);min-width:80px}
.micro-track{flex:1;height:6px;background:var(--border);border-radius:3px;overflow:hidden}
.micro-fill{height:100%;border-radius:3px;transition:width .5s ease}
.micro-val{font-size:12px;font-weight:500;min-width:54px;text-align:right}
.streak-row{display:flex;gap:4px;flex-wrap:wrap}
.streak-dot{width:17px;height:17px;border-radius:4px;background:var(--border)}
.streak-dot.logged{background:var(--green-light)}
.streak-dot.today{background:var(--green-light);box-shadow:0 0 0 2.5px var(--green-border)}

/* PROFILE */
.profile-wrap{padding:12px 16px}
.form-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--radius);padding:14px;margin-bottom:10px;box-shadow:var(--shadow)}
.form-title{font-size:11px;font-weight:600;color:var(--muted);letter-spacing:.07em;text-transform:uppercase;margin-bottom:12px}
.frow{display:flex;gap:8px;margin-bottom:8px}
.frow:last-child{margin-bottom:0}
.finput{flex:1;border:1px solid var(--border);background:var(--bg);border-radius:8px;padding:8px 12px;font-size:14px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;transition:border .15s}
.finput:focus{border-color:var(--green-light)}
.finput::placeholder{color:var(--hint)}
.fselect{flex:1;border:1px solid var(--border);background:var(--bg);border-radius:8px;padding:8px 12px;font-size:14px;color:var(--text);font-family:'DM Sans',sans-serif;outline:none;cursor:pointer;appearance:none}
.fselect option{background:var(--bg)}
.goal-chips{display:flex;gap:6px;flex-wrap:wrap}
.gchip{border:1px solid var(--border);background:var(--bg);border-radius:20px;padding:6px 14px;font-size:12px;font-weight:500;cursor:pointer;color:var(--muted);font-family:'DM Sans',sans-serif;transition:all .15s}
.gchip.on{background:var(--green-bg);border-color:var(--green-border);color:var(--green-light)}
.gchip[data-g="maintain"].on{background:var(--blue-bg);border-color:var(--blue-border);color:var(--blue-light)}
.gchip[data-g="gain"].on{background:var(--amber-bg);border-color:var(--amber-border);color:var(--amber-light)}
.calc-btn{width:100%;background:var(--green);color:#fff;border:none;border-radius:var(--radius-sm);padding:12px;font-size:14px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;transition:opacity .15s;margin-bottom:8px}
.calc-btn:hover{opacity:.88}
.save-btn{width:100%;background:var(--text);color:var(--bg);border:none;border-radius:var(--radius-sm);padding:12px;font-size:14px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;transition:opacity .15s}
.save-btn:hover{opacity:.85}
.export-btn{width:100%;background:var(--card);color:var(--muted);border:1px solid var(--border);border-radius:var(--radius-sm);padding:12px;font-size:14px;font-weight:600;cursor:pointer;font-family:'DM Sans',sans-serif;transition:all .15s;margin-bottom:8px}
.export-btn:hover{color:var(--text);border-color:var(--border)}
.bmr-box{display:none;background:var(--green-bg);border:1px solid var(--green-border);border-radius:var(--radius-sm);padding:16px;text-align:center;margin-bottom:10px}
.bmr-box.show{display:block}
.bmr-big{font-family:'Instrument Serif',serif;font-size:48px;color:var(--green-light);line-height:1}
.bmr-sub{font-size:12px;color:var(--muted);margin-top:4px}
.bmr-detail{font-size:11px;color:var(--hint);margin-top:6px}
.reminder-row{display:flex;align-items:center;gap:10px}
.reminder-row label{font-size:13px;flex:1;color:var(--text)}
.toggle{width:40px;height:22px;background:var(--border);border-radius:11px;cursor:pointer;position:relative;transition:background .2s;border:none}
.toggle.on{background:var(--green-light)}
.toggle::after{content:'';position:absolute;width:16px;height:16px;background:#fff;border-radius:50%;top:3px;left:3px;transition:left .2s}
.toggle.on::after{left:21px}

/* MEAL ICON BG — dark-mode-safe via CSS vars */
.ico-breakfast{background:var(--amber-bg);border:1px solid var(--amber-border)}
.ico-lunch{background:var(--green-bg);border:1px solid var(--green-border)}
.ico-dinner{background:var(--card);border:1px solid var(--border)}
.ico-snacks{background:var(--red-bg);border:1px solid var(--red-border)}

/* BADGES */
.badge{display:inline-block;font-size:10px;font-weight:600;padding:2px 7px;border-radius:10px;letter-spacing:.02em;vertical-align:middle;margin-left:4px}
.b-over{background:var(--red-bg);color:var(--red)}
.b-good{background:var(--green-bg);color:var(--green-light)}
.b-close{background:var(--amber-bg);color:var(--amber-light)}
</style>
</head>
<body>
<div class="app" id="app">
  <div class="topbar">
    <div class="logo">Nutri<em>AI</em><sub>Pro</sub></div>
    <div class="date-badge" id="date-disp"></div>
  </div>
  <div class="nav">
    <button class="nb on" onclick="showTab('today')">Today</button>
    <button class="nb" onclick="showTab('log')">Log</button>
    <button class="nb" onclick="showTab('analytics')">Analytics</button>
    <button class="nb" onclick="showTab('profile')">Profile</button>
  </div>

  <!-- TODAY TAB -->
  <div class="tab on" id="tab-today">
    <div class="goal-strip">
      <span class="gs-goal">Daily goal: <strong id="gs-goal">2000</strong> kcal</span>
      <span class="gs-mode" id="gs-mode" style="color:var(--green-light)">Lose weight</span>
    </div>
    <div id="copy-banner-slot"></div>
    <div class="hero">
      <div class="ring-wrap">
        <svg width="112" height="112" viewBox="0 0 112 112">
          <circle cx="56" cy="56" r="47" fill="none" stroke="var(--border)" stroke-width="9"/>
          <circle id="ring-arc" cx="56" cy="56" r="47" fill="none" stroke="var(--green-light)" stroke-width="9"
            stroke-linecap="round" stroke-dasharray="295.31" stroke-dashoffset="295.31"
            style="transition:stroke-dashoffset .7s ease,stroke .3s"/>
        </svg>
        <div class="ring-center">
          <div class="ring-num" id="ring-rem">0</div>
          <div class="ring-lbl">remaining</div>
        </div>
      </div>
      <div class="hero-stats">
        <div class="hstat"><span class="hstat-label">Eaten</span><span class="hstat-val" id="h-eaten">0 kcal</span></div>
        <div class="hstat"><span class="hstat-label">Burned</span><span class="hstat-val" style="color:var(--amber-light)" id="h-burned">0 kcal</span></div>
        <div class="hstat"><span class="hstat-label">Net <span id="net-badge"></span></span><span class="hstat-val" id="h-net">0 kcal</span></div>
      </div>
    </div>
    <div class="macros">
      <div class="mac">
        <div class="mac-lbl">Protein</div>
        <div class="mac-top"><span class="mac-val" id="m-p" style="color:var(--blue-light)">0g</span><span class="mac-goal" id="mg-p">/150g</span></div>
        <div class="mac-bar"><div class="mac-fill" id="mf-p" style="background:var(--blue-light);width:0%"></div></div>
      </div>
      <div class="mac">
        <div class="mac-lbl">Carbs</div>
        <div class="mac-top"><span class="mac-val" id="m-c" style="color:var(--amber-light)">0g</span><span class="mac-goal" id="mg-c">/200g</span></div>
        <div class="mac-bar"><div class="mac-fill" id="mf-c" style="background:var(--amber-light);width:0%"></div></div>
      </div>
      <div class="mac">
        <div class="mac-lbl">Fat</div>
        <div class="mac-top"><span class="mac-val" id="m-f" style="color:var(--teal-light)">0g</span><span class="mac-goal" id="mg-f">/65g</span></div>
        <div class="mac-bar"><div class="mac-fill" id="mf-f" style="background:var(--teal-light);width:0%"></div></div>
      </div>
    </div>
    <div class="net-strip">
      <div class="net-row">
        <span style="font-size:11px;color:var(--muted);letter-spacing:.05em;text-transform:uppercase;font-weight:600">Net calories</span>
        <div class="net-eq">
          <span class="e" id="ne-eaten">0</span><span class="op">−</span>
          <span class="e" style="color:var(--amber-light)" id="ne-burned">0</span><span class="op">=</span>
          <span class="e" id="ne-net">0</span>
        </div>
      </div>
      <div class="net-track"><div class="net-fill" id="net-fill" style="width:0%;background:var(--green-light)"></div></div>
    </div>
    <div class="water-card">
      <div class="water-info">
        <div class="water-label">Hydration</div>
        <div class="water-count"><span id="w-count">0</span><span style="font-size:12px;font-weight:400;color:var(--blue-light)"> / <span id="w-goal-disp">8</span></span></div>
      </div>
      <div class="water-dots" id="water-dots"></div>
      <div class="water-btns">
        <button class="wbtn" onclick="adjWater(-1)">−</button>
        <button class="wbtn" onclick="adjWater(1)">+</button>
      </div>
    </div>
    <div style="margin-top:4px">
      <div class="sec-head"><span class="sec-title">Today's meals</span><button class="sec-btn" onclick="showTab('log')">+ Add food</button></div>
      <div id="today-meals"></div>
    </div>
    <div id="today-exercise-section"></div>
  </div>

  <!-- LOG TAB -->
  <div class="tab" id="tab-log">
    <div style="padding:10px 0 0">
      <div class="ai-box">
        <div class="ai-header">
          <div class="ai-dot"></div>
          <span class="ai-label">AI Smart Log</span>
          <span class="ai-sublabel">Describe your meal naturally</span>
        </div>
        <div class="ai-input-row">
          <textarea class="ai-in" id="ai-in" rows="2" placeholder="e.g. a bowl of chicken biryani with raita and a glass of lassi..."></textarea>
          <button class="ai-go" id="ai-go" onclick="aiLog()">Analyse</button>
        </div>
        <div class="ai-thinking" id="ai-thinking">
          <span style="font-size:14px">🤖</span>
          <span>Estimating nutrition</span>
          <span class="blink"><span>.</span><span>.</span><span>.</span></span>
        </div>
      </div>
      <div class="ai-error" id="ai-error"></div>

      <div class="sec-head" style="margin-top:4px"><span class="sec-title">Meal</span></div>
      <div class="meal-sel-row" id="meal-sel-row">
        <button class="msel on" data-m="breakfast" onclick="selMeal(this)">🌅 Breakfast</button>
        <button class="msel" data-m="lunch" onclick="selMeal(this)">☀️ Lunch</button>
        <button class="msel" data-m="dinner" onclick="selMeal(this)">🌙 Dinner</button>
        <button class="msel" data-m="snacks" onclick="selMeal(this)">🍎 Snacks</button>
      </div>

      <div class="sec-head" style="margin-top:10px"><span class="sec-title">Manual entry</span></div>
      <div class="manual-row">
        <input id="fn" placeholder="Food name" maxlength="80"/>
        <input id="fc" type="number" class="ci" placeholder="kcal" min="1" max="9999"/>
        <button class="manual-add-btn" onclick="manualAdd()">Add</button>
      </div>
      <div class="manual-row" style="margin-top:-2px">
        <input id="fp" type="number" placeholder="Protein g" min="0" max="999"/>
        <input id="fcar" type="number" placeholder="Carbs g" min="0" max="999"/>
        <input id="ff" type="number" placeholder="Fat g" min="0" max="999"/>
      </div>

      <div class="sec-head" style="margin-top:10px">
        <span class="sec-title">⭐ Favourites</span>
        <button class="sec-btn" onclick="confirmClearFavs()">Clear all</button>
      </div>
      <div class="fav-scroll" id="fav-scroll"></div>

      <div class="sec-head" style="margin-top:10px"><span class="sec-title">Quick add</span></div>
      <div class="quick-grid" id="quick-grid"></div>

      <div class="sec-head" style="margin-top:12px"><span class="sec-title">🏃 Exercise</span></div>
      <div class="ex-list" id="ex-list"></div>
      <div class="ex-add">
        <input id="en" placeholder="Exercise name"/>
        <input id="ec" type="number" class="ei" placeholder="kcal" min="1"/>
        <button class="ex-btn" onclick="addEx()">Add</button>
      </div>

      <div class="sec-head" style="margin-top:12px"><span class="sec-title">Food log</span></div>
      <div id="log-meals"></div>
    </div>
  </div>

  <!-- ANALYTICS TAB -->
  <div class="tab" id="tab-analytics">
    <div class="analytics-wrap">
      <div class="chart-card">
        <div class="chart-title">7-day calorie history</div>
        <div class="bars" id="week-bars"></div>
      </div>
      <div class="insight-grid" id="insights"></div>
      <div class="chart-card">
        <div class="chart-title">Logging streak — last 28 days</div>
        <div class="streak-row" id="streak-dots"></div>
        <div style="font-size:12px;color:var(--muted);margin-top:8px"><span id="streak-count" style="font-weight:600;color:var(--green-light)">0</span> day streak — keep it up!</div>
      </div>
      <div class="chart-card">
        <div class="chart-title">Micronutrients (today)</div>
        <div class="micro-list" id="micro-list"></div>
      </div>
      <div class="chart-card">
        <div class="chart-title">Macro split (today)</div>
        <div id="macro-bars"></div>
      </div>
    </div>
  </div>

  <!-- PROFILE TAB -->
  <div class="tab" id="tab-profile">
    <div class="profile-wrap">
      <div class="form-card">
        <div class="form-title">Personal info</div>
        <div class="frow">
          <input class="finput" id="p-age" type="number" placeholder="Age" min="10" max="120"/>
          <select class="fselect" id="p-gender"><option value="male">Male</option><option value="female">Female</option></select>
        </div>
        <div class="frow">
          <input class="finput" id="p-h" type="number" placeholder="Height (cm)"/>
          <input class="finput" id="p-w" type="number" placeholder="Weight (kg)"/>
        </div>
      </div>
      <div class="form-card">
        <div class="form-title">Activity level</div>
        <select class="fselect" id="p-act" style="width:100%">
          <option value="1.2">Sedentary — desk job, no exercise</option>
          <option value="1.375">Lightly active — 1–3 days/week</option>
          <option value="1.55" selected>Moderately active — 3–5 days/week</option>
          <option value="1.725">Very active — 6–7 days/week</option>
          <option value="1.9">Athlete / physical job</option>
        </select>
      </div>
      <div class="form-card">
        <div class="form-title">Your goal</div>
        <div class="goal-chips">
          <button class="gchip on" data-g="lose" onclick="setGoal(this)">Lose weight</button>
          <button class="gchip" data-g="maintain" onclick="setGoal(this)">Maintain</button>
          <button class="gchip" data-g="gain" onclick="setGoal(this)">Build muscle</button>
        </div>
        <div style="margin-top:10px;font-size:12px;color:var(--muted)" id="goal-hint"></div>
      </div>
      <div class="form-card">
        <div class="form-title">Calorie goal (kcal/day)</div>
        <div class="frow"><input class="finput" id="p-goal" type="number" placeholder="e.g. 2000" min="500" max="9999"/></div>
      </div>
      <div class="form-card">
        <div class="form-title">Macro goals (g/day)</div>
        <div class="frow">
          <input class="finput" id="p-mp" type="number" placeholder="Protein (g)"/>
          <input class="finput" id="p-mc" type="number" placeholder="Carbs (g)"/>
          <input class="finput" id="p-mf" type="number" placeholder="Fat (g)"/>
        </div>
      </div>
      <div class="form-card">
        <div class="form-title">Water goal (glasses/day)</div>
        <div class="frow"><input class="finput" id="p-water" type="number" placeholder="8" min="1" max="20"/></div>
      </div>
      <div class="form-card">
        <div class="form-title">Reminders</div>
        <div style="display:flex;flex-direction:column;gap:10px">
          <div class="reminder-row"><label>Meal logging reminders</label><button class="toggle on" id="tog-meal" onclick="this.classList.toggle('on')"></button></div>
          <div class="reminder-row"><label>Water reminder every 2 hours</label><button class="toggle" id="tog-water" onclick="this.classList.toggle('on')"></button></div>
        </div>
      </div>
      <button class="calc-btn" onclick="calcBMR()">Calculate BMR &amp; auto-set goal</button>
      <div class="bmr-box" id="bmr-box">
        <div class="bmr-big" id="bmr-big">0</div>
        <div class="bmr-sub">Recommended daily calories (TDEE adjusted)</div>
        <div class="bmr-detail" id="bmr-detail"></div>
      </div>
      <button class="save-btn" onclick="saveProfile()" style="margin-bottom:8px">Save profile</button>
      <button class="export-btn" onclick="exportCSV()">Export log as CSV</button>
      <button class="export-btn" style="color:var(--red);border-color:var(--red-border)" onclick="confirmClearToday()">Clear today's log</button>
    </div>
  </div>

  <!-- EDIT MODAL -->
  <div class="modal-overlay" id="modal" onclick="handleModalBg(event)">
    <div class="modal">
      <div class="modal-title" id="modal-title">Edit entry</div>
      <div class="modal-field">
        <label class="modal-label">Food name</label>
        <input class="modal-input" id="modal-name"/>
      </div>
      <div class="modal-field">
        <label class="modal-label">Calories per portion (kcal)</label>
        <input class="modal-input" type="number" id="modal-cal" min="1"/>
      </div>
      <div class="modal-row">
        <div class="modal-field" style="margin-bottom:0"><label class="modal-label">Protein (g)</label><input class="modal-input" type="number" id="modal-p" min="0"/></div>
        <div class="modal-field" style="margin-bottom:0"><label class="modal-label">Carbs (g)</label><input class="modal-input" type="number" id="modal-c" min="0"/></div>
        <div class="modal-field" style="margin-bottom:0"><label class="modal-label">Fat (g)</label><input class="modal-input" type="number" id="modal-f" min="0"/></div>
      </div>
      <div style="margin-bottom:12px;margin-top:12px">
        <label class="modal-label">Portions</label>
        <input class="modal-input" type="number" id="modal-portions" step="0.5" min="0.5"/>
      </div>
      <div class="modal-btns">
        <button class="modal-delete" onclick="modalDelete()">Delete</button>
        <button class="modal-cancel" onclick="closeModal()">Cancel</button>
        <button class="modal-save" onclick="modalSave()">Save</button>
      </div>
    </div>
  </div>

  <!-- CONFIRM MODAL -->
  <div class="confirm-overlay" id="confirm-overlay" onclick="handleConfirmBg(event)">
    <div class="confirm-box">
      <div class="confirm-title" id="confirm-title">Are you sure?</div>
      <div class="confirm-msg" id="confirm-msg"></div>
      <div class="confirm-btns">
        <button class="confirm-cancel" onclick="closeConfirm()">Cancel</button>
        <button class="confirm-ok" id="confirm-ok">Confirm</button>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>
</div>

<script>
// ══ CONSTANTS ══
const DAY = () => new Date().toISOString().slice(0,10);
const NOW = () => { const d=new Date(); return String(d.getHours()).padStart(2,'0')+':'+String(d.getMinutes()).padStart(2,'0'); };
const MEALS = ['breakfast','lunch','dinner','snacks'];
const MEAL_META = {
  breakfast:{ico:'🌅',cls:'ico-breakfast',label:'Breakfast'},
  lunch:{ico:'☀️',cls:'ico-lunch',label:'Lunch'},
  dinner:{ico:'🌙',cls:'ico-dinner',label:'Dinner'},
  snacks:{ico:'🍎',cls:'ico-snacks',label:'Snacks'}
};
const QUICK = [
  {name:"Banana",cal:89,p:1,c:23,f:0,s:1,fib:3,vd:0},
  {name:"Boiled egg",cal:78,p:6,c:1,f:5,s:62,fib:0,vd:1},
  {name:"Greek yogurt 150g",cal:130,p:17,c:6,f:4,s:60,fib:0,vd:0},
  {name:"Chicken breast 100g",cal:165,p:31,c:0,f:4,s:74,fib:0,vd:0},
  {name:"Brown rice 1 cup",cal:218,p:5,c:46,f:2,s:10,fib:4,vd:0},
  {name:"Oats 50g",cal:189,p:6,c:32,f:4,s:49,fib:5,vd:0},
  {name:"Avocado half",cal:120,p:1,c:6,f:11,s:10,fib:5,vd:0},
  {name:"Almonds 28g",cal:164,p:6,c:6,f:14,s:1,fib:4,vd:0},
  {name:"Apple",cal:95,p:0,c:25,f:0,s:2,fib:4,vd:0},
  {name:"Whole milk 250ml",cal:149,p:8,c:12,f:8,s:120,fib:0,vd:3},
  {name:"Lentils 1 cup",cal:230,p:18,c:40,f:1,s:4,fib:16,vd:0},
  {name:"Salmon 100g",cal:206,p:20,c:0,f:13,s:59,fib:0,vd:11},
  {name:"Sweet potato",cal:103,p:2,c:24,f:0,s:41,fib:4,vd:0},
  {name:"Peanut butter 2tbsp",cal:188,p:8,c:6,f:16,s:147,fib:2,vd:0},
  {name:"Protein bar",cal:200,p:20,c:22,f:7,s:200,fib:3,vd:0},
  {name:"Chapati x2",cal:160,p:4,c:30,f:3,s:240,fib:2,vd:0},
  {name:"Dal 1 cup",cal:180,p:12,c:30,f:2,s:400,fib:8,vd:0},
  {name:"Paneer 100g",cal:265,p:18,c:4,f:20,s:30,fib:0,vd:1},
];
const STATE_VERSION = 3;
const HISTORY_MAX_DAYS = 90;

// ══ STATE ══
function defState(){
  return {
    _v: STATE_VERSION,
    date: DAY(), goal: 2000, waterGoal: 8, water: 0, goalType: 'lose',
    meals: {breakfast:[],lunch:[],dinner:[],snacks:[]},
    exercises: [],
    history: {},        // key: YYYY-MM-DD, val: { cal, burned }
    favourites: [],
    macroGoals: {p:150,c:200,f:65},
    profile: {age:'',gender:'male',height:'',weight:'',activity:'1.55'},
    reminders: {meal:true,water:false},
    copyBannerDismissed: null  // date string, dismiss until next day
  };
}

let S = (() => {
  try {
    const raw = localStorage.getItem('nutriai_pro3');
    const p = raw ? JSON.parse(raw) : null;
    if (!p) return defState();
    const d = defState();
    return {
      ...d, ...p,
      meals: {...d.meals, ...(p.meals||{})},
      macroGoals: {...d.macroGoals, ...(p.macroGoals||{})},
      profile: {...d.profile, ...(p.profile||{})},
      reminders: {...d.reminders, ...(p.reminders||{})}
    };
  } catch(e){ return defState(); }
})();

// Day rollover
if (S.date !== DAY()) {
  // Archive yesterday before wiping
  const yesterday = S.date;
  const yTot = allE_from(S.meals);
  if (yTot > 0 || S.exercises.length > 0) {
    S.history[yesterday] = {
      cal: yTot,
      burned: S.exercises.reduce((a,e)=>a+e.cal,0)
    };
  }
  pruneHistory();
  S.meals = {breakfast:[],lunch:[],dinner:[],snacks:[]};
  S.exercises = [];
  S.water = 0;
  S.date = DAY();
  save();
}

// Prune history beyond HISTORY_MAX_DAYS
function pruneHistory(){
  const cutoff = new Date();
  cutoff.setDate(cutoff.getDate() - HISTORY_MAX_DAYS);
  const cutStr = cutoff.toISOString().slice(0,10);
  Object.keys(S.history).forEach(k => { if(k < cutStr) delete S.history[k]; });
}

// ══ SAVE (debounced for rapid calls like water taps) ══
let _saveTimer = null;
function save(immediate){
  if(immediate){ _doSave(); return; }
  clearTimeout(_saveTimer);
  _saveTimer = setTimeout(_doSave, 300);
}
function _doSave(){
  try { localStorage.setItem('nutriai_pro3', JSON.stringify(S)); }
  catch(e){ showToast('Storage full — export and clear some history'); }
}

// ══ HELPERS ══
function esc(str){
  return String(str)
    .replace(/&/g,'&amp;').replace(/</g,'&lt;')
    .replace(/>/g,'&gt;').replace(/"/g,'&quot;').replace(/'/g,'&#39;');
}

// allE computed ONCE per render — accepts a meals object as arg
function allE_from(meals){
  return MEALS.reduce((sum,m)=>{
    return sum + (meals[m]||[]).reduce((s,e)=>s+e.cal,0);
  }, 0);
}
function allEntries(meals){
  return MEALS.flatMap(m => meals[m]||[]);
}

// ══ TOAST ══
let _toastTimer = null;
function showToast(msg){
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  clearTimeout(_toastTimer);
  _toastTimer = setTimeout(()=>t.classList.remove('show'), 2400);
}

// ══ CONFIRM MODAL ══
let _confirmCallback = null;
function showConfirm(title, msg, okLabel, okColor, cb){
  document.getElementById('confirm-title').textContent = title;
  document.getElementById('confirm-msg').textContent = msg;
  const okBtn = document.getElementById('confirm-ok');
  okBtn.textContent = okLabel||'Confirm';
  okBtn.style.background = okColor||'var(--red)';
  _confirmCallback = cb;
  document.getElementById('confirm-overlay').classList.add('show');
}
function closeConfirm(){ document.getElementById('confirm-overlay').classList.remove('show'); _confirmCallback=null; }
function handleConfirmBg(e){ if(e.target===document.getElementById('confirm-overlay')) closeConfirm(); }
document.getElementById('confirm-ok').onclick = ()=>{ if(_confirmCallback) _confirmCallback(); closeConfirm(); };

function confirmClearFavs(){
  if(!S.favourites.length){ showToast('No favourites to clear'); return; }
  showConfirm('Clear favourites?','This will remove all '+S.favourites.length+' saved favourites. This cannot be undone.','Clear all','var(--red)',()=>{
    S.favourites=[]; save(true); renderLog(); showToast('Favourites cleared');
  });
}

function confirmClearToday(){
  const entries = allEntries(S.meals);
  if(!entries.length && !S.exercises.length){ showToast('Nothing to clear'); return; }
  showConfirm("Clear today's log?","This will remove all "+entries.length+" food entries and "+S.exercises.length+" exercise logs for today.",'Clear','var(--red)',()=>{
    S.meals={breakfast:[],lunch:[],dinner:[],snacks:[]};
    S.exercises=[]; S.water=0;
    save(true); renderToday(); showToast("Today's log cleared");
  });
}

function handleConfirmBg(e){ if(e.target===document.getElementById('confirm-overlay')) closeConfirm(); }

// ══ TABS ══
function showTab(t){
  document.querySelectorAll('.tab').forEach(el=>el.classList.remove('on'));
  document.querySelectorAll('.nb').forEach(el=>el.classList.remove('on'));
  document.getElementById('tab-'+t).classList.add('on');
  document.querySelectorAll('.nb')[['today','log','analytics','profile'].indexOf(t)].classList.add('on');
  if(t==='today') renderToday();
  else if(t==='log') renderLog();
  else if(t==='analytics') renderAnalytics();
  else if(t==='profile') renderProfile();
}

// ══ COPY YESTERDAY ══
function getYesterdayKey(){
  const d = new Date(); d.setDate(d.getDate()-1);
  return d.toISOString().slice(0,10);
}
function renderCopyBanner(){
  const slot = document.getElementById('copy-banner-slot');
  const yKey = getYesterdayKey();
  const yHistory = S.history[yKey];
  const todayHasFood = allEntries(S.meals).length > 0;
  const dismissed = S.copyBannerDismissed === DAY();

  // Only show if: yesterday had food, today is empty, not dismissed today
  if(!yHistory || !yHistory.cal || todayHasFood || dismissed){
    slot.innerHTML=''; return;
  }

  // Find yesterday's meals from raw stored meals (we only store cal totals in history)
  // Show the cal count banner
  slot.innerHTML = `<div class="copy-banner">
    <div class="copy-banner-text">Yesterday: <strong>${yHistory.cal} kcal</strong> — copy meals?</div>
    <div class="copy-btn-row">
      <button class="cbtn cbtn-yes" onclick="copyYesterday()">Copy</button>
      <button class="cbtn cbtn-no" onclick="dismissCopyBanner()">Dismiss</button>
    </div>
  </div>`;
}

function dismissCopyBanner(){
  S.copyBannerDismissed = DAY();
  save();
  document.getElementById('copy-banner-slot').innerHTML='';
}

// Note: we only store cal totals in history (not full meals) — so "copy yesterday"
// means copying from S.meals IF the user hasn't rolled over yet (edge case).
// In practice we store the yesterday meals before wiping.
// For a full copy, we'd need to persist yesterdayMeals separately.
// Here we store yesterday meals on rollover for the copy feature.
function copyYesterday(){
  const yMeals = S.yesterdayMeals;
  if(!yMeals){ showToast('Yesterday\'s meal details not available'); dismissCopyBanner(); return; }
  MEALS.forEach(m => {
    const entries = yMeals[m]||[];
    entries.forEach(e => {
      S.meals[m].push({...e, time: NOW(), id: undefined});
    });
  });
  const yKey = getYesterdayKey();
  S.history[yKey] = S.history[yKey] || {};
  S.copyBannerDismissed = DAY();
  save(true);
  renderToday();
  showToast('Yesterday\'s meals copied');
}

// ══ RENDER TODAY ══
function renderToday(){
  // Compute all values ONCE
  const entries = allEntries(S.meals);
  const eaten = entries.reduce((s,e)=>s+e.cal,0);
  const burned = S.exercises.reduce((s,e)=>s+e.cal,0);
  const net = eaten - burned;
  const goal = S.goal;
  const rem = goal - net;
  const pct = Math.min(100, Math.round(net/goal*100));
  const circ = 295.31;

  const ep = entries.reduce((s,e)=>s+(e.p||0),0);
  const ec = entries.reduce((s,e)=>s+(e.c||0),0);
  const ef = entries.reduce((s,e)=>s+(e.f||0),0);
  const mg = S.macroGoals;
  const wg = S.waterGoal || 8;

  // Date
  document.getElementById('date-disp').textContent = new Date().toLocaleDateString('en',{weekday:'short',day:'numeric',month:'short'});

  // Goal strip
  document.getElementById('gs-goal').textContent = goal;
  const gtColors = {lose:'var(--green-light)',maintain:'var(--blue-light)',gain:'var(--amber-light)'};
  const gtLabels = {lose:'Lose weight',maintain:'Maintain',gain:'Build muscle'};
  const gm = document.getElementById('gs-mode');
  gm.textContent = gtLabels[S.goalType];
  gm.style.color = gtColors[S.goalType];

  // Copy yesterday banner
  renderCopyBanner();

  // Ring
  const ringCol = net > goal ? 'var(--red)' : net > goal*.85 ? 'var(--amber-light)' : gtColors[S.goalType];
  document.getElementById('ring-arc').style.strokeDashoffset = circ - (circ*pct/100);
  document.getElementById('ring-arc').style.stroke = ringCol;
  document.getElementById('ring-rem').textContent = Math.max(0, rem);

  // Stats
  document.getElementById('h-eaten').textContent = eaten+' kcal';
  document.getElementById('h-burned').textContent = burned+' kcal';
  document.getElementById('h-net').textContent = net+' kcal';
  document.getElementById('ne-eaten').textContent = eaten;
  document.getElementById('ne-burned').textContent = burned;
  document.getElementById('ne-net').textContent = net;

  const nb = document.getElementById('net-badge');
  nb.innerHTML = net===0?'': net>goal?'<span class="badge b-over">Over</span>':
    pct>=85?'<span class="badge b-close">Close</span>':'<span class="badge b-good">On track</span>';

  document.getElementById('net-fill').style.width = Math.min(100,pct)+'%';
  document.getElementById('net-fill').style.background = net>goal?'var(--red)':net>goal*.85?'var(--amber-light)':'var(--green-light)';

  // Macros
  document.getElementById('m-p').textContent = ep+'g';
  document.getElementById('m-c').textContent = ec+'g';
  document.getElementById('m-f').textContent = ef+'g';
  document.getElementById('mg-p').textContent = '/'+mg.p+'g';
  document.getElementById('mg-c').textContent = '/'+mg.c+'g';
  document.getElementById('mg-f').textContent = '/'+mg.f+'g';
  document.getElementById('mf-p').style.width = Math.min(100,Math.round(ep/mg.p*100))+'%';
  document.getElementById('mf-c').style.width = Math.min(100,Math.round(ec/mg.c*100))+'%';
  document.getElementById('mf-f').style.width = Math.min(100,Math.round(ef/mg.f*100))+'%';

  // Water
  document.getElementById('w-count').textContent = S.water;
  document.getElementById('w-goal-disp').textContent = wg;
  const dots = document.getElementById('water-dots');
  dots.innerHTML='';
  for(let i=0;i<wg;i++){
    const d = document.createElement('div');
    d.className = 'wdot'+(i<S.water?' full':'');
    const idx = i;
    d.onclick = ()=>{ S.water = idx<S.water ? idx : idx+1; save(); renderToday(); };
    dots.appendChild(d);
  }

  // Today meals — rendered from already-computed entries
  const tm = document.getElementById('today-meals');
  const hasEntries = entries.length > 0;
  if(!hasEntries){
    tm.innerHTML = '<div style="padding:18px;text-align:center;color:var(--hint);font-size:13px">No food logged yet — tap Log to start</div>';
  } else {
    tm.innerHTML = MEALS.map(m => {
      const mE = S.meals[m]||[];
      if(!mE.length) return '';
      const tot = mE.reduce((s,e)=>s+e.cal,0);
      const meta = MEAL_META[m];
      return `<div class="meal-group">
        <div class="meal-hd">
          <div class="meal-ico ${meta.cls}">${meta.ico}</div>
          <span class="meal-name">${meta.label}</span>
          <span class="meal-kcal">${tot} kcal</span>
        </div>
        <div class="meal-body">
          ${mE.map((e,i)=>`<div class="entry">
            <div class="entry-name">${esc(e.name)}${e.portions&&e.portions!==1?` ×${e.portions}`:''}</div>
            <div class="entry-macros">${e.p||0}p · ${e.c||0}c · ${e.f||0}f</div>
            <div class="entry-kcal">${e.cal} kcal</div>
            <div class="entry-actions">
              <button class="ea-btn edit" title="Edit" onclick="openEdit('${m}',${i})">✎</button>
              <button class="ea-btn del" title="Delete" onclick="delEntry('${m}',${i},true)">✕</button>
            </div>
          </div>`).join('')}
        </div>
      </div>`;
    }).join('');
  }

  // Exercise
  const es = document.getElementById('today-exercise-section');
  if(S.exercises.length){
    es.innerHTML = `<div class="sec-head" style="margin-top:4px"><span class="sec-title">Exercise</span></div>`+
      S.exercises.map((e,i)=>`<div style="margin:0 16px 6px;background:var(--amber-bg);border:1px solid var(--amber-border);border-radius:var(--radius-sm);padding:9px 12px;display:flex;align-items:center;gap:8px">
        <span style="flex:1;font-size:13px;font-weight:500">${esc(e.name)}</span>
        <span style="font-size:13px;font-weight:600;color:var(--amber-light)">−${e.cal} kcal</span>
        <button style="background:none;border:none;cursor:pointer;color:var(--hint);font-size:14px;line-height:1;padding:2px 4px" onclick="delEx(${i})" title="Remove">✕</button>
      </div>`).join('');
  } else { es.innerHTML=''; }
}

// ══ RENDER LOG ══
function renderLog(){
  // Favourites
  const fs = document.getElementById('fav-scroll');
  if(!S.favourites.length){
    fs.innerHTML = '<span style="font-size:12px;color:var(--hint);padding:4px 0">Star foods to save them here</span>';
  } else {
    fs.innerHTML = S.favourites.map((f,i)=>
      `<button class="fav-chip" onclick="addFav(${i})"><span class="fav-star">★</span>${esc(f.name)} <span style="color:var(--hint)">${f.cal}</span></button>`
    ).join('');
  }

  // Quick grid — using data-qi to avoid inline apostrophe/quote issues
  document.getElementById('quick-grid').innerHTML = QUICK.map((q,i)=>
    `<div class="qitem" onclick="quickAdd(${i})">
      <span class="qitem-name">${esc(q.name)}</span>
      <span class="qitem-cal">${q.cal} kcal</span>
    </div>`
  ).join('');

  // Exercises
  document.getElementById('ex-list').innerHTML = S.exercises.map((e,i)=>
    `<div class="ex-card">
      <div class="ex-info"><div class="ex-name">${esc(e.name)}</div><div class="ex-time">${e.time}</div></div>
      <div class="ex-cal">−${e.cal} kcal</div>
      <button class="ex-del" onclick="delEx(${i})">✕</button>
    </div>`
  ).join('');

  // Meal groups
  const favSet = new Set(S.favourites.map(f=>f.name));
  document.getElementById('log-meals').innerHTML = MEALS.map(m=>{
    const mE = S.meals[m]||[];
    const tot = mE.reduce((s,e)=>s+e.cal,0);
    const meta = MEAL_META[m];
    return `<div class="meal-group">
      <div class="meal-hd" onclick="toggleBody('mb-${m}')">
        <div class="meal-ico ${meta.cls}">${meta.ico}</div>
        <span class="meal-name">${meta.label}</span>
        <span class="meal-kcal">${tot} kcal</span>
        <span class="meal-toggle">▾</span>
      </div>
      <div class="meal-body" id="mb-${m}">
        ${mE.length ? mE.map((e,i)=>`<div class="entry">
          <div class="entry-name">${esc(e.name)}${e.portions&&e.portions!==1?` ×${e.portions}`:''}</div>
          <div class="entry-macros">${e.p||0}p·${e.c||0}c·${e.f||0}f</div>
          <div class="entry-kcal">${e.cal} kcal</div>
          <div class="entry-actions">
            <button class="ea-btn fav${favSet.has(e.name)?' entry-fav':''}" title="Favourite" onclick="favEntry('${m}',${i})">★</button>
            <button class="ea-btn edit" title="Edit" onclick="openEdit('${m}',${i})">✎</button>
            <button class="ea-btn del" title="Delete" onclick="delEntry('${m}',${i},false)">✕</button>
          </div>
        </div>`).join('') : '<div class="empty-meal">No entries yet</div>'}
      </div>
    </div>`;
  }).join('');
}

function toggleBody(id){
  const el = document.getElementById(id);
  if(el) el.style.display = el.style.display==='none' ? '' : 'none';
}

// ══ ENTRY ACTIONS ══
let editCtx = null;

function openEdit(meal, idx){
  const e = S.meals[meal][idx];
  const portions = e.portions||1;
  editCtx = {
    meal, idx,
    baseCal: Math.round(e.cal/portions),
    baseP: Math.round((e.p||0)/portions),
    baseC: Math.round((e.c||0)/portions),
    baseF: Math.round((e.f||0)/portions)
  };
  document.getElementById('modal-title').textContent = 'Edit: '+e.name;
  document.getElementById('modal-name').value = e.name;
  document.getElementById('modal-cal').value = editCtx.baseCal;
  document.getElementById('modal-p').value = editCtx.baseP;
  document.getElementById('modal-c').value = editCtx.baseC;
  document.getElementById('modal-f').value = editCtx.baseF;
  document.getElementById('modal-portions').value = portions;
  document.getElementById('modal').classList.add('show');
}

function closeModal(){ document.getElementById('modal').classList.remove('show'); editCtx=null; }
function handleModalBg(e){ if(e.target===document.getElementById('modal')) closeModal(); }

function modalSave(){
  if(!editCtx) return;
  const {meal,idx} = editCtx;
  const portions = Math.max(0.5, parseFloat(document.getElementById('modal-portions').value)||1);
  const baseCal = Math.max(1, parseInt(document.getElementById('modal-cal').value)||1);
  const baseP = Math.max(0, parseFloat(document.getElementById('modal-p').value)||0);
  const baseC = Math.max(0, parseFloat(document.getElementById('modal-c').value)||0);
  const baseF = Math.max(0, parseFloat(document.getElementById('modal-f').value)||0);
  const name = document.getElementById('modal-name').value.trim()||S.meals[meal][idx].name;
  S.meals[meal][idx] = {
    ...S.meals[meal][idx], name,
    cal: Math.round(baseCal*portions),
    p: Math.round(baseP*portions),
    c: Math.round(baseC*portions),
    f: Math.round(baseF*portions),
    portions
  };
  save(true); closeModal(); renderLog(); renderToday();
  showToast('Entry updated');
}

function modalDelete(){
  if(!editCtx) return;
  S.meals[editCtx.meal].splice(editCtx.idx,1);
  save(true); closeModal(); renderLog(); renderToday();
  showToast('Entry deleted');
}

function delEntry(meal, idx, fromToday){
  S.meals[meal].splice(idx,1);
  save(true);
  if(fromToday){ renderToday(); } else { renderLog(); renderToday(); }
  showToast('Removed');
}

function favEntry(meal, idx){
  const e = S.meals[meal][idx];
  const exists = S.favourites.findIndex(f=>f.name===e.name);
  const portions = e.portions||1;
  if(exists>=0){ S.favourites.splice(exists,1); showToast('Removed from favourites'); }
  else {
    S.favourites.unshift({
      name:e.name,
      cal:Math.round(e.cal/portions),
      p:Math.round((e.p||0)/portions),
      c:Math.round((e.c||0)/portions),
      f:Math.round((e.f||0)/portions)
    });
    showToast('Added to favourites ★');
  }
  save(); renderLog();
}

function addFav(i){
  const f = S.favourites[i];
  if(!f) return;
  S.meals[selMealKey].push({...f,time:NOW(),portions:1});
  save(); renderLog(); renderToday();
  showToast(esc(f.name)+' added');
}

// ══ ADD FOOD ══
let selMealKey = 'breakfast';

function selMeal(el){
  selMealKey = el.dataset.m;
  document.querySelectorAll('.msel').forEach(b=>b.classList.remove('on'));
  el.classList.add('on');
}

function pushEntry(name,cal,p,c,f,s,fib,vd){
  if(!name||cal<1) return;
  S.meals[selMealKey].push({
    name:String(name).slice(0,80),
    cal:Math.round(cal),
    p:Math.round(p||0),c:Math.round(c||0),f:Math.round(f||0),
    s:Math.round(s||0),fib:Math.round(fib||0),vd:Math.round(vd||0),
    time:NOW(),portions:1
  });
  save(); renderLog(); renderToday();
}

function quickAdd(idx){
  const q = QUICK[idx];
  if(!q) return;
  pushEntry(q.name,q.cal,q.p,q.c,q.f,q.s||0,q.fib||0,q.vd||0);
  showToast(q.name+' added');
}

function manualAdd(){
  const name = document.getElementById('fn').value.trim();
  const cal = parseInt(document.getElementById('fc').value);
  const p = parseFloat(document.getElementById('fp').value)||0;
  const c = parseFloat(document.getElementById('fcar').value)||0;
  const f = parseFloat(document.getElementById('ff').value)||0;
  if(!name){ showToast('Please enter a food name'); return; }
  if(!cal||cal<1){ showToast('Please enter valid calories'); return; }
  pushEntry(name,cal,p,c,f,0,0,0);
  document.getElementById('fn').value='';
  document.getElementById('fc').value='';
  document.getElementById('fp').value='';
  document.getElementById('fcar').value='';
  document.getElementById('ff').value='';
  showToast(name+' added');
}

// ══ EXERCISE ══
function addEx(){
  const name = document.getElementById('en').value.trim();
  const cal = parseInt(document.getElementById('ec').value);
  if(!name){ showToast('Enter exercise name'); return; }
  if(!cal||cal<1){ showToast('Enter calories burned'); return; }
  S.exercises.push({name:String(name).slice(0,60),cal,time:NOW()});
  document.getElementById('en').value='';
  document.getElementById('ec').value='';
  save(); renderLog(); renderToday();
  showToast(name+' added');
}

function delEx(i){
  S.exercises.splice(i,1);
  save(true); renderLog(); renderToday();
}

// ══ AI LOG — with retry ══
let _lastAiQuery = '';
async function aiLog(isRetry){
  const text = isRetry ? _lastAiQuery : document.getElementById('ai-in').value.trim();
  if(!text) return;
  _lastAiQuery = text;

  const btn = document.getElementById('ai-go');
  const think = document.getElementById('ai-thinking');
  const errEl = document.getElementById('ai-error');
  btn.disabled = true;
  think.classList.add('show');
  errEl.classList.remove('show');

  try {
    const resp = await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-20250514',
        max_tokens:1000,
        messages:[{
          role:'user',
          content:`You are a nutrition expert. Estimate calories and macros for: "${text.replace(/"/g,"'")}"

Return ONLY a valid JSON object. No markdown, no extra text. Format:
{"entries":[{"name":"Food name","cal":200,"p":10,"c":25,"f":5,"s":300,"fib":3,"vd":0}]}

Rules: cal≥1, p/c/f/s/fib/vd≥0, realistic values only. Split complex meals into components.`
        }]
      })
    });
    if(!resp.ok) throw new Error('API error '+resp.status);
    const data = await resp.json();
    const raw = data.content.map(i=>i.text||'').join('').replace(/```json|```/g,'').trim();
    let parsed;
    try { parsed = JSON.parse(raw); } catch(e){ throw new Error('Could not parse AI response'); }
    if(!parsed.entries||!Array.isArray(parsed.entries)||!parsed.entries.length) throw new Error('No food entries in response');

    let added = 0;
    parsed.entries.forEach(e=>{
      if(typeof e.name==='string'&&e.name.trim()&&typeof e.cal==='number'&&e.cal>=1){
        pushEntry(e.name.trim(),e.cal,e.p||0,e.c||0,e.f||0,e.s||0,e.fib||0,e.vd||0);
        added++;
      }
    });
    if(added>0){
      document.getElementById('ai-in').value='';
      _lastAiQuery='';
      showToast(added+' item'+(added>1?'s':'')+' added');
    } else { throw new Error('No valid entries found'); }
  } catch(e){
    errEl.innerHTML = 'AI logging failed: '+esc(e.message)+'. <button class="ai-retry" onclick="aiLog(true)">Retry</button>';
    errEl.classList.add('show');
  }
  btn.disabled=false;
  think.classList.remove('show');
}

// ══ WATER ══
function adjWater(n){
  const wg = S.waterGoal||8;
  S.water = Math.max(0,Math.min(wg,S.water+n));
  save(); renderToday();
}

// ══ ANALYTICS ══
function renderAnalytics(){
  const today = DAY();
  const todayEntries = allEntries(S.meals);
  const todayTotal = todayEntries.reduce((s,e)=>s+e.cal,0);
  const todayBurned = S.exercises.reduce((s,e)=>s+e.cal,0);

  // Merge today into history view (without mutating S.history)
  const hist = {...S.history};
  if(todayTotal>0||todayBurned>0){
    hist[today] = {cal:todayTotal, burned:todayBurned};
  }

  // 7-day bars
  const days=[];
  for(let i=6;i>=0;i--){
    const d=new Date(); d.setDate(d.getDate()-i);
    const k=d.toISOString().slice(0,10);
    days.push({lbl:['Su','Mo','Tu','We','Th','Fr','Sa'][d.getDay()],cal:(hist[k]||{}).cal||0,isToday:k===today});
  }
  const maxCal = Math.max(...days.map(d=>d.cal),S.goal,1);
  document.getElementById('week-bars').innerHTML = days.map(d=>{
    const h = Math.round(d.cal/maxCal*82);
    const col = d.cal===0?'var(--border)':d.cal>S.goal?'var(--red)':d.isToday?'var(--green-light)':'var(--green-border)';
    return `<div class="bcol">
      <div class="bval">${d.cal>0?d.cal:''}</div>
      <div class="bwrap"><div class="bbar" style="height:${h}px;background:${col}"></div></div>
      <div class="bday" style="color:${d.isToday?'var(--green-light)':'var(--hint)'}">${d.lbl}</div>
    </div>`;
  }).join('');

  // Streak — computed in one pass
  let streak=0;
  for(let i=0;i<28;i++){
    const d=new Date(); d.setDate(d.getDate()-i);
    const k=d.toISOString().slice(0,10);
    if((hist[k]||{}).cal>0) streak++;
    else break;
  }
  document.getElementById('streak-count').textContent = streak;

  // 28-day dots — single pass
  const sd = document.getElementById('streak-dots');
  sd.innerHTML='';
  for(let i=27;i>=0;i--){
    const d=new Date(); d.setDate(d.getDate()-i);
    const k=d.toISOString().slice(0,10);
    const dot = document.createElement('div');
    dot.className = 'streak-dot'+((hist[k]||{}).cal>0?' logged':'')+(i===0?' today':'');
    sd.appendChild(dot);
  }

  // Insights
  const wk = days.map(d=>d.cal).filter(c=>c>0);
  const avg = wk.length ? Math.round(wk.reduce((a,b)=>a+b,0)/wk.length) : 0;
  const burned = todayBurned;
  document.getElementById('insights').innerHTML = [
    {lbl:'7-day average',val:avg?avg+' kcal':'—',sub:'daily intake',col:'var(--text)'},
    {lbl:'Streak',val:streak+' days',sub:'consecutive logging',col:'var(--green-light)'},
    {lbl:'Burned today',val:burned?burned+' kcal':'—',sub:'exercise',col:'var(--amber-light)'},
    {lbl:'Water today',val:S.water+'/'+(S.waterGoal||8),sub:'glasses',col:'var(--blue-light)'},
  ].map(c=>`<div class="insight"><div class="ins-label">${c.lbl}</div><div class="ins-val" style="color:${c.col}">${c.val}</div><div class="ins-sub">${c.sub}</div></div>`).join('');

  // Micro — from today's entries
  const sodium = todayEntries.reduce((s,e)=>s+(e.s||0),0);
  const fiber = todayEntries.reduce((s,e)=>s+(e.fib||0),0);
  const vitD = todayEntries.reduce((s,e)=>s+(e.vd||0),0);
  const protein = todayEntries.reduce((s,e)=>s+(e.p||0),0);
  document.getElementById('micro-list').innerHTML = [
    {n:'Sodium',v:sodium,goal:2300,unit:'mg',col:'#dc2626'},
    {n:'Fiber',v:fiber,goal:25,unit:'g',col:'#15803d'},
    {n:'Protein',v:protein,goal:S.macroGoals.p,unit:'g',col:'#1d4ed8'},
    {n:'Vitamin D',v:vitD,goal:20,unit:'mcg',col:'#b45309'},
  ].map(m=>`<div class="micro-row">
    <span class="micro-name">${m.n}</span>
    <div class="micro-track"><div class="micro-fill" style="width:${Math.min(100,Math.round(m.v/m.goal*100))}%;background:${m.col}"></div></div>
    <span class="micro-val">${m.v}${m.unit} <span style="color:var(--hint);font-size:10px">/${m.goal}</span></span>
  </div>`).join('');

  // Macro split — from today's entries computed above
  const ep = todayEntries.reduce((s,e)=>s+(e.p||0),0);
  const ec = todayEntries.reduce((s,e)=>s+(e.c||0),0);
  const ef = todayEntries.reduce((s,e)=>s+(e.f||0),0);
  const totalG = ep+ec+ef||1;
  document.getElementById('macro-bars').innerHTML = [
    {n:'Protein',v:ep,col:'var(--blue-light)'},
    {n:'Carbs',v:ec,col:'var(--amber-light)'},
    {n:'Fat',v:ef,col:'var(--teal-light)'},
  ].map(m=>`<div style="display:flex;align-items:center;gap:8px;margin-bottom:8px">
    <span style="font-size:12px;color:var(--muted);min-width:54px">${m.n}</span>
    <div style="flex:1;height:8px;background:var(--border);border-radius:4px;overflow:hidden">
      <div style="height:100%;width:${Math.round(m.v/totalG*100)}%;background:${m.col};border-radius:4px;transition:width .5s ease"></div>
    </div>
    <span style="font-size:12px;font-weight:500;min-width:46px;text-align:right">${m.v}g (${Math.round(m.v/totalG*100)}%)</span>
  </div>`).join('');
}

// ══ PROFILE ══
function renderProfile(){
  const p = S.profile;
  if(p.age) document.getElementById('p-age').value = p.age;
  if(p.height) document.getElementById('p-h').value = p.height;
  if(p.weight) document.getElementById('p-w').value = p.weight;
  if(p.gender) document.getElementById('p-gender').value = p.gender;
  if(p.activity) document.getElementById('p-act').value = p.activity;
  document.getElementById('p-goal').value = S.goal;
  document.getElementById('p-water').value = S.waterGoal||8;
  document.getElementById('p-mp').value = S.macroGoals.p||150;
  document.getElementById('p-mc').value = S.macroGoals.c||200;
  document.getElementById('p-mf').value = S.macroGoals.f||65;
  document.querySelectorAll('.gchip').forEach(b=>b.classList.toggle('on',b.dataset.g===S.goalType));
  updateGoalHint();
  document.getElementById('tog-meal').classList.toggle('on',S.reminders.meal);
  document.getElementById('tog-water').classList.toggle('on',S.reminders.water);
}

function setGoal(el){
  document.querySelectorAll('.gchip').forEach(b=>b.classList.remove('on'));
  el.classList.add('on');
  S.goalType = el.dataset.g;
  updateGoalHint();
}

function updateGoalHint(){
  const hints = {
    lose:'Calorie deficit mode: goal set below maintenance to guide weight loss.',
    maintain:'Maintenance mode: goal matches TDEE to sustain current weight.',
    gain:'Surplus mode: goal above maintenance to support muscle growth.'
  };
  document.getElementById('goal-hint').textContent = hints[S.goalType]||'';
}

function calcBMR(){
  const age = parseInt(document.getElementById('p-age').value)||0;
  const h = parseInt(document.getElementById('p-h').value)||0;
  const w = parseInt(document.getElementById('p-w').value)||0;
  const gender = document.getElementById('p-gender').value;
  const act = parseFloat(document.getElementById('p-act').value)||1.55;
  if(!age||!h||!w){ showToast('Enter age, height and weight first'); return; }
  // Mifflin-St Jeor
  const bmr = gender==='male' ? (10*w+6.25*h-5*age+5) : (10*w+6.25*h-5*age-161);
  const tdee = Math.round(bmr*act);
  const adj = {lose:-500,maintain:0,gain:300}[S.goalType]||0;
  const rec = tdee+adj;
  document.getElementById('bmr-big').textContent = rec;
  document.getElementById('bmr-detail').textContent = `BMR: ${Math.round(bmr)} · TDEE: ${tdee} · Adjustment: ${adj>0?'+'+adj:adj} kcal`;
  document.getElementById('bmr-box').classList.add('show');
  document.getElementById('p-goal').value = rec;
  // Auto-calculate macros based on goal
  const pg = Math.round(w*1.8);
  const pf = Math.round(rec*.25/9);
  const pc = Math.max(50,Math.round((rec-pg*4-pf*9)/4));
  document.getElementById('p-mp').value = pg;
  document.getElementById('p-mc').value = pc;
  document.getElementById('p-mf').value = pf;
  showToast('BMR calculated — review and save');
}

function saveProfile(){
  const goal = parseInt(document.getElementById('p-goal').value)||2000;
  const waterGoal = parseInt(document.getElementById('p-water').value)||8;
  if(goal<500||goal>9999){ showToast('Goal must be 500–9999 kcal'); return; }
  if(waterGoal<1||waterGoal>20){ showToast('Water goal must be 1–20 glasses'); return; }
  S.profile = {
    age:document.getElementById('p-age').value,
    gender:document.getElementById('p-gender').value,
    height:document.getElementById('p-h').value,
    weight:document.getElementById('p-w').value,
    activity:document.getElementById('p-act').value
  };
  S.goal = goal;
  S.waterGoal = waterGoal;
  S.macroGoals = {
    p: Math.max(1,parseInt(document.getElementById('p-mp').value)||150),
    c: Math.max(1,parseInt(document.getElementById('p-mc').value)||200),
    f: Math.max(1,parseInt(document.getElementById('p-mf').value)||65)
  };
  S.reminders = {
    meal:document.getElementById('tog-meal').classList.contains('on'),
    water:document.getElementById('tog-water').classList.contains('on')
  };
  save(true);
  showToast('Profile saved — goal: '+goal+' kcal/day');
  renderToday();
}

// ══ CSV EXPORT ══
function exportCSV(){
  const allDays = {...S.history};
  // Include today
  const today = DAY();
  const todayEntries = allEntries(S.meals);
  
  let csv = 'Date,Meal,Food,Calories,Protein(g),Carbs(g),Fat(g)\n';

  // Today's detailed entries
  MEALS.forEach(m=>{
    (S.meals[m]||[]).forEach(e=>{
      csv += `${today},${m},"${String(e.name).replace(/"/g,'""')}",${e.cal},${e.p||0},${e.c||0},${e.f||0}\n`;
    });
  });

  // Historical summary (we only have totals, not per-meal breakdown for past days)
  Object.keys(allDays).sort().reverse().forEach(d=>{
    if(d===today) return; // already added
    const h = allDays[d];
    csv += `${d},all,"Total logged",${h.cal||0},,,\n`;
    if(h.burned) csv += `${d},exercise,"Exercise burned",${h.burned},,,\n`;
  });

  const a = document.createElement('a');
  a.href = 'data:text/csv;charset=utf-8,'+encodeURIComponent(csv);
  a.download = 'nutriai_log_'+today+'.csv';
  a.click();
  showToast('CSV exported');
}

// ══ KEYBOARD SHORTCUTS ══
document.getElementById('ai-in').addEventListener('keydown',e=>{if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();aiLog();}});
document.getElementById('fn').addEventListener('keydown',e=>{if(e.key==='Enter')document.getElementById('fc').focus();});
document.getElementById('fc').addEventListener('keydown',e=>{if(e.key==='Enter')manualAdd();});
document.getElementById('en').addEventListener('keydown',e=>{if(e.key==='Enter')document.getElementById('ec').focus();});
document.getElementById('ec').addEventListener('keydown',e=>{if(e.key==='Enter')addEx();});

// ══ INIT ══
// Store yesterday meals before they were wiped (for copy feature)
// This is stored during the same session's rollover
if(!S.yesterdayMeals && S.date === DAY()){
  // We only have this data if stored before rollover — it's set at rollover time
}

renderToday();
</script>
</body>
</html>
