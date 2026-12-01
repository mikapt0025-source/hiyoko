<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>仕事の進め方＆視野の広さ検定</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=M+PLUS+Rounded+1c:wght@400;500;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'M PLUS Rounded 1c', 'Inter', sans-serif;
            background-color: #fdfbf7;
            color: #334155;
        }
        .fade-in {
            animation: fadeIn 0.35s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- ヘッダー -->
    <header class="bg-white/90 backdrop-blur-md border-b border-amber-200/80 sticky top-0 z-50 shadow-sm">
        <div class="max-w-4xl mx-auto px-4 py-3.5 flex flex-col md:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-3">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-400 flex items-center justify-center text-white text-2xl shadow-sm">
                    🎓
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="text-lg sm:text-xl font-extrabold text-slate-800 tracking-tight">仕事の進め方＆視野の広さ検定</h1>
                    </div>
                    <p class="text-xs text-slate-500 font-medium">普段の「口癖」からあなたの自走レベルと強みを判定！</p>
                </div>
            </div>

            <!-- 3つのナビゲーションタブ -->
            <nav class="flex bg-amber-100/70 p-1 rounded-2xl w-full md:w-auto gap-1">
                <button onclick="switchTab('test')" id="tab-test" class="flex-1 md:flex-none px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-amber-500 text-white shadow-sm">
                    📝 検定を受ける
                </button>
                <button onclick="switchTab('levels')" id="tab-levels" class="flex-1 md:flex-none px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-amber-900/70 hover:text-amber-950 transition-all">
                    🏅 5級〜1級一覧
                </button>
                <button onclick="switchTab('dict')" id="tab-dict" class="flex-1 md:flex-none px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-amber-900/70 hover:text-amber-950 transition-all">
                    💡 口癖ランクアップ辞典
                </button>
            </nav>
        </div>
    </header>

    <!-- メインコンテンツ -->
    <main class="flex-grow max-w-4xl w-full mx-auto px-4 py-6 sm:py-9">

        <!-- ========================================== -->
        <!-- タブ1：検定を受ける（イントロ / 質問 / 認定証） -->
        <!-- ========================================== -->
        <div id="view-test" class="space-y-6">

            <!-- 1. イントロ＆受検者情報入力画面 -->
            <section id="screen-intro" class="bg-white rounded-3xl shadow-sm border-2 border-amber-100 p-6 sm:p-10 fade-in">
                <div class="text-center">
                    <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-amber-100 text-amber-800 text-xs font-bold mb-4">
                        <span>✨ 所要時間：約1分（全6問）</span>
                    </div>
                    
                    <div class="text-4xl sm:text-5xl mb-3">🐣🌱🚀🧭👑</div>
                    
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-800 mb-3 leading-snug">
                        あなたの仕事の進め方は何級？<br>
                        <span class="text-teal-600">「聞き方のクセ」</span>でわかる現在地チェック
                    </h2>
                    
                    <p class="text-slate-600 max-w-xl mx-auto leading-relaxed mb-6 text-sm sm:text-base">
                        上司や先輩に確認するとき、<strong>「これ、やっていいですか？」</strong>と聞くか、<strong>「これはやったらいけませんか？」</strong>と聞くか。<br>
                        普段のちょっとした言い回しから、あなたの<strong>「動ける幅（裁量）」</strong>と<strong>「周囲・リスクの見え方（視野の広さ）」</strong>を5級〜1級で楽しく判定します！
                    </p>
                </div>

                <!-- 3つの特徴カード -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 max-w-2xl mx-auto mb-6 text-left">
                    <div class="bg-amber-50/70 p-3.5 rounded-2xl border border-amber-100">
                        <div class="text-amber-700 font-bold text-xs sm:text-sm mb-1">🏅 5級〜1級で認定</div>
                        <p class="text-xs text-slate-600 leading-relaxed">ひよこ級から自走マスター級まで、今のスタイルを認定証でお知らせ。</p>
                    </div>
                    <div class="bg-teal-50/70 p-3.5 rounded-2xl border border-teal-100">
                        <div class="text-teal-700 font-bold text-xs sm:text-sm mb-1">🔭 視野のバランス診断</div>
                        <p class="text-xs text-slate-600 leading-relaxed">行動力とリスク察知力のバランスを分析し、うっかり見落としを防ぎます。</p>
                    </div>
                    <div class="bg-orange-50/70 p-3.5 rounded-2xl border border-orange-100">
                        <div class="text-orange-700 font-bold text-xs sm:text-sm mb-1">💬 魔法の言い換え術</div>
                        <p class="text-xs text-slate-600 leading-relaxed">明日からすぐ使える「1ランク上の確認フレーズ」をプレゼント！</p>
                    </div>
                </div>

                <!-- みんなの受検分布グラフ（リアルタイム集計） -->
                <div class="max-w-2xl mx-auto bg-amber-50/50 p-5 rounded-2xl border-2 border-amber-200/70 mb-6 text-left">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                        <div class="flex items-center gap-2 text-sm font-extrabold text-amber-950">
                            <span>📊</span>
                            <span>みんなの受検結果分布（リアルタイム集計）</span>
                        </div>
                        <span id="dist-total-badge" class="text-xs font-extrabold bg-amber-200/80 text-amber-900 px-3 py-1 rounded-full">
                            データ読み込み中...
                        </span>
                    </div>
                    <div id="dist-chart-container" class="space-y-2.5">
                        <div class="text-xs text-slate-400 text-center py-3">スプレッドシートから集計データを取得しています...</div>
                    </div>
                </div>

                <!-- 受検者情報入力フォーム -->
                <form id="user-form" onsubmit="handleStartSubmit(event)" class="max-w-2xl mx-auto bg-slate-50/90 p-5 sm:p-6 rounded-2xl border-2 border-amber-200/80 space-y-4 text-left mb-2">
                    <div class="flex items-center gap-2 text-sm font-extrabold text-slate-800 border-b border-slate-200 pb-2">
                        <span>🪪</span>
                        <span>認定証の発行情報を入力してください</span>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div>
                            <label for="input-nickname" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
                                お名前（ニックネーム可） <span class="text-rose-500 text-xs font-extrabold">*必須</span>
                            </label>
                            <input type="text" id="input-nickname" required placeholder="例：たなか / フロアの佐藤"
                                class="w-full px-3.5 py-3 rounded-xl border-2 border-slate-200 bg-white focus:border-teal-500 focus:outline-none transition text-sm font-bold text-slate-800">
                        </div>

                        <div>
                            <label for="input-job" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
                                職種・担当領域
                            </label>
                            <select id="input-job"
                                class="w-full px-3.5 py-3 rounded-xl border-2 border-slate-200 bg-white focus:border-teal-500 focus:outline-none transition text-xs sm:text-sm font-bold text-slate-700">
                                <option value="介護・福祉・保育（ケア・支援）">介護・福祉・保育（ケア・支援）</option>
                                <option value="医療・看護・リハビリ">医療・看護・リハビリ</option>
                                <option value="営業・販売・接客サービス">営業・販売・接客サービス</option>
                                <option value="事務・管理・バックオフィス">事務・管理・バックオフィス</option>
                                <option value="企画・マーケティング・広報">企画・マーケティング・広報</option>
                                <option value="エンジニア・IT・クリエイティブ制作">エンジニア・IT・クリエイティブ制作</option>
                                <option value="現場オペレーション・製造・物流">現場オペレーション・製造・物流</option>
                                <option value="その他">その他</option>
                            </select>
                        </div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                        <div>
                            <label for="input-career" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
                                働き方・今の立場
                            </label>
                            <select id="input-career"
                                class="w-full px-3.5 py-3 rounded-xl border-2 border-slate-200 bg-white focus:border-teal-500 focus:outline-none transition text-xs sm:text-sm font-bold text-slate-700">
                                <option value="パート・アルバイト・派遣スタッフ">パート・アルバイト・派遣スタッフ</option>
                                <option value="一般・レギュラースタッフ（正社員・契約）">一般・レギュラースタッフ（正社員・契約）</option>
                                <option value="中堅・ベテラン（後輩のフォローも担当）">中堅・ベテラン（後輩のフォローも担当）</option>
                                <option value="リーダー・主任・マネージャー">リーダー・主任・マネージャー</option>
                                <option value="施設長・管理者・経営層">施設長・管理者・経営層</option>
                            </select>
                        </div>

                        <div>
                            <label for="input-experience" class="block text-xs sm:text-sm font-bold text-slate-700 mb-1.5">
                                この仕事の経験年数
                            </label>
                            <select id="input-experience"
                                class="w-full px-3.5 py-3 rounded-xl border-2 border-slate-200 bg-white focus:border-teal-500 focus:outline-none transition text-xs sm:text-sm font-bold text-slate-700">
                                <option value="1年未満（新人）">1年未満（新人）</option>
                                <option value="1〜2年目">1〜2年目</option>
                                <option value="3〜5年目">3〜5年目</option>
                                <option value="6〜10年目">6〜10年目</option>
                                <option value="11年以上（ベテラン）">11年以上（ベテラン）</option>
                            </select>
                        </div>
                    </div>

                    <div class="pt-2 text-center">
                        <button type="submit" class="w-full px-8 py-4 bg-gradient-to-r from-teal-500 to-emerald-500 hover:from-teal-600 hover:to-emerald-600 text-white font-extrabold rounded-2xl shadow-lg shadow-teal-500/25 transition-all transform hover:-translate-y-0.5 text-base sm:text-lg">
                            検定をスタートする！ 🚀
                        </button>
                    </div>
                </form>
            </section>

            <!-- 2. 質問画面 -->
            <section id="screen-quiz" class="hidden bg-white rounded-3xl shadow-sm border-2 border-amber-100 p-6 sm:p-8 fade-in">
                <div class="mb-6">
                    <div class="flex justify-between items-center text-xs font-bold text-slate-500 mb-2">
                        <span id="q-progress-text" class="px-3 py-1 bg-amber-100 text-amber-800 rounded-full">第 1 問 / 全 6 問</span>
                        <span id="q-progress-pct" class="text-teal-600">17%</span>
                    </div>
                    <div class="w-full bg-slate-100 rounded-full h-3 overflow-hidden p-0.5">
                        <div id="q-progress-bar" class="bg-gradient-to-r from-amber-400 to-teal-500 h-2 rounded-full transition-all duration-300" style="width: 16.6%"></div>
                    </div>
                </div>

                <div class="mb-6">
                    <span id="q-badge" class="inline-block text-xs font-bold text-teal-700 bg-teal-50 px-3 py-1 rounded-lg mb-2">シチュエーション</span>
                    <h3 id="q-title" class="text-lg sm:text-2xl font-extrabold text-slate-800 leading-snug">
                        質問文がここに表示されます
                    </h3>
                </div>

                <div id="q-options" class="space-y-3 mb-7">
                    <!-- JSで動的生成 -->
                </div>

                <div class="flex justify-between items-center pt-4 border-t border-slate-100">
                    <button id="btn-back" onclick="goPrevQuestion()" class="px-4 py-2 text-xs sm:text-sm font-bold text-slate-500 hover:text-slate-800 hover:bg-slate-100 rounded-xl transition-colors disabled:opacity-30 disabled:pointer-events-none">
                        ← 前の問題に戻る
                    </button>
                    <span class="text-xs text-slate-400">一番近いものを1つタップしてね</span>
                </div>
            </section>

            <!-- 3. 検定結果画面（認定証スタイル） -->
            <section id="screen-result" class="hidden space-y-6 fade-in">
                
                <!-- スプレッドシート保存ステータス -->
                <div id="save-status-bar" class="text-center text-xs font-bold py-2 px-4 rounded-full bg-slate-100 text-slate-600 max-w-md mx-auto">
                    集計中...
                </div>

                <!-- 認定証カード -->
                <div class="bg-white rounded-3xl shadow-md border-4 border-amber-300 overflow-hidden relative">
                    <div class="bg-gradient-to-r from-amber-400 via-orange-400 to-amber-400 text-white px-6 py-4 text-center relative">
                        <p class="text-xs sm:text-sm font-extrabold tracking-widest uppercase opacity-95">
                            ★ 仕事の進め方＆視野の広さ検定 認定証 ★
                        </p>
                    </div>

                    <div class="p-6 sm:p-9 space-y-7">
                        <!-- 受検者氏名＆属性印字 -->
                        <div class="text-center bg-amber-50/60 border border-amber-200/80 rounded-2xl py-3.5 px-4 max-w-xl mx-auto">
                            <p id="res-user-meta" class="text-xs font-bold text-slate-500 mb-1">職種 / 働き方 / 経験年数</p>
                            <p class="text-lg sm:text-2xl font-extrabold text-slate-800">
                                <span id="res-user-name" class="underline decoration-amber-400 decoration-4 underline-offset-4">〇〇</span> 殿
                            </p>
                        </div>

                        <!-- 等級バッジ＆タイトル -->
                        <div class="text-center space-y-3 pb-6 border-b-2 border-dashed border-amber-200">
                            <div id="res-emoji" class="text-6xl sm:text-7xl drop-shadow-sm">🚀</div>
                            <div>
                                <span id="res-grade-pill" class="inline-block px-4 py-1 rounded-full bg-amber-100 text-amber-900 font-extrabold text-sm sm:text-base mb-2">
                                    認定：3級
                                </span>
                                <h2 id="res-title" class="text-2xl sm:text-4xl font-extrabold text-slate-800 tracking-tight">
                                    枠を広げるチャレンジャー級
                                </h2>
                            </div>
                            <p id="res-subtitle" class="text-sm sm:text-base font-bold text-teal-700 bg-teal-50 inline-block px-4 py-1.5 rounded-xl">
                                「これ、やったらいけませんか？」と聞いて動ける幅を広げるタイプ！
                            </p>
                            <p id="res-desc" class="text-sm text-slate-600 max-w-2xl mx-auto leading-relaxed pt-2">
                                解説文がここに入ります。
                            </p>
                        </div>

                        <!-- 強み＆視野のバランスチェック -->
                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                            <div class="bg-emerald-50/80 border-2 border-emerald-200/80 rounded-2xl p-5">
                                <h3 class="font-extrabold text-emerald-900 text-base mb-2 flex items-center gap-2">
                                    <span class="text-xl">✨</span> あなたの強み・いいところ
                                </h3>
                                <p id="res-strength" class="text-sm text-emerald-950/85 leading-relaxed">
                                    強みの解説
                                </p>
                            </div>

                            <div id="res-balance-box" class="bg-amber-50/90 border-2 border-amber-300 rounded-2xl p-5">
                                <h3 id="res-balance-title" class="font-extrabold text-amber-900 text-base mb-2 flex items-center gap-2">
                                    <span class="text-xl">💡</span> 視野のバランスチェック
                                </h3>
                                <p id="res-balance-text" class="text-sm text-amber-950/85 leading-relaxed">
                                    バランスチェックの解説
                                </p>
                            </div>
                        </div>

                        <!-- 次の級へランクアップする秘訣 -->
                        <div class="bg-teal-50/70 border-2 border-teal-200 rounded-2xl p-5 sm:p-6 space-y-4">
                            <div class="flex items-center gap-2">
                                <span class="px-3 py-1 bg-teal-600 text-white text-xs font-extrabold rounded-lg">ランクアップの秘訣</span>
                                <h3 id="res-next-heading" class="font-extrabold text-teal-950 text-base sm:text-lg">
                                    次の級へ進むためのワンポイント！
                                </h3>
                            </div>
                            <p id="res-next-advice" class="text-sm text-slate-700 leading-relaxed">
                                アドバイス文
                            </p>

                            <div class="bg-white rounded-2xl p-4 border border-teal-100 space-y-3">
                                <div class="text-xs font-extrabold text-teal-700">💬 明日から使える「魔法の言い換え」</div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                                    <div class="p-3.5 rounded-xl bg-slate-100">
                                        <span class="inline-block text-[11px] font-bold px-2 py-0.5 bg-slate-300 text-slate-700 rounded mb-1">いつもの口癖 (Before)</span>
                                        <p id="res-before" class="text-sm font-bold text-slate-600">「これ、やったらいけませんか？」</p>
                                    </div>
                                    <div class="p-3.5 rounded-xl bg-gradient-to-br from-teal-50 to-emerald-50 border border-teal-200">
                                        <span class="inline-block text-[11px] font-bold px-2 py-0.5 bg-teal-600 text-white rounded mb-1">ランクアップ後 (After)</span>
                                        <p id="res-after" class="text-sm font-extrabold text-teal-950">「〇〇には気をつけますが、他は進めていいですか？」</p>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- 5級〜1級の傾向バランスチャート -->
                        <div class="bg-slate-50 rounded-2xl p-5 border border-slate-200/80">
                            <div class="flex justify-between items-center mb-3">
                                <h3 class="text-sm font-extrabold text-slate-700">📊 あなたの各級バランス分布</h3>
                                <span class="text-xs text-slate-400">6問の回答傾向から算出</span>
                            </div>
                            <div id="res-chart" class="space-y-2.5">
                                <!-- JSでバーを生成 -->
                            </div>
                        </div>

                        <!-- シェア＆再挑戦ボタン -->
                        <div class="flex flex-col sm:flex-row gap-3 pt-2">
                            <button onclick="copyShareText()" class="flex-1 py-4 px-6 bg-amber-500 hover:bg-amber-600 text-white font-extrabold rounded-2xl shadow-md shadow-amber-500/20 transition-all flex items-center justify-center gap-2 text-sm sm:text-base">
                                📋 検定結果をコピーしてシェア
                            </button>
                            <button onclick="switchTab('levels')" class="py-4 px-5 bg-teal-50 hover:bg-teal-100 text-teal-800 border border-teal-200 font-bold rounded-2xl transition-all text-sm">
                                🏅 全レベル一覧を見る
                            </button>
                            <button onclick="backToIntro()" class="py-4 px-5 bg-white hover:bg-slate-50 text-slate-600 border border-slate-200 font-bold rounded-2xl transition-all text-sm">
                                🔄 最初に戻る
                            </button>
                        </div>
                    </div>
                </div>
            </section>
        </div>

        <!-- ========================================== -->
        <!-- タブ2：5級〜1級レベル一覧 -->
        <!-- ========================================== -->
        <div id="view-levels" class="hidden space-y-6 fade-in">
            <div class="bg-white rounded-3xl shadow-sm border-2 border-amber-100 p-6 sm:p-8">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <span class="inline-block px-3 py-1 bg-amber-100 text-amber-800 text-xs font-extrabold rounded-full mb-2">ステップアップ全体図</span>
                    <h2 class="text-2xl font-extrabold text-slate-800 mb-2">5級〜1級 レベル一覧マップ</h2>
                    <p class="text-sm text-slate-600">
                        仕事に慣れて視野が広がるにつれて、確認の仕方は「点」から「枠」、そして「目的からの逆算」へと進化していきます。
                    </p>
                </div>

                <div id="levels-list-container" class="space-y-4">
                    <!-- JSで1級から5級までカードを生成 -->
                </div>
            </div>
        </div>

        <!-- ========================================== -->
        <!-- タブ3：口癖ランクアップ辞典 -->
        <!-- ========================================== -->
        <div id="view-dict" class="hidden space-y-6 fade-in">
            <div class="bg-white rounded-3xl shadow-sm border-2 border-amber-100 p-6 sm:p-8">
                <div class="text-center max-w-2xl mx-auto mb-8">
                    <span class="inline-block px-3 py-1 bg-teal-100 text-teal-800 text-xs font-extrabold rounded-full mb-2">明日から使えるフレーズ集</span>
                    <h2 class="text-2xl font-extrabold text-slate-800 mb-2">口癖ランクアップ辞典</h2>
                    <p class="text-sm text-slate-600">
                        普段何気なく使っている確認フレーズに「自分の仮説やリスク認識」を1ミリ足すだけで、任される範囲が一気に広がります！
                    </p>
                </div>

                <div id="dict-cards-container" class="space-y-5">
                    <!-- JSで変換カードを生成 -->
                </div>
            </div>
        </div>

    </main>

    <!-- フッター -->
    <footer class="py-6 text-center text-xs text-slate-400">
        <p>🎓 仕事の進め方＆視野の広さ検定 — 自分の現在地を知って楽しくレベルアップ！</p>
    </footer>

    <!-- トースト通知 -->
    <div id="toast" class="fixed bottom-5 left-1/2 transform -translate-x-1/2 translate-y-24 opacity-0 bg-slate-800 text-white px-6 py-3.5 rounded-2xl shadow-xl text-sm font-bold flex items-center gap-2 transition-all duration-300 z-50 pointer-events-none whitespace-nowrap">
        <span>✅</span>
        <span id="toast-msg">クリップボードにコピーしました！</span>
    </div>

    <script>
        // ==========================================
        // ★ここにご自身のGASウェブアプリURLを貼り付けてください★
        // ==========================================
        const GAS_API_URL = "ここにGASのウェブアプリURLを貼る";

        // ==========================================
        // マスタデータ：5級（Stage 0）〜 1級（Stage 4）
        // ==========================================
        const GRADES = [
            {
                stage: 0,
                gradeName: "5級",
                fullTitle: "指示待ちのひよこ級",
                emoji: "🐣",
                subtitle: "「次は何をすればいいですか？」と一歩目を探しているスタート段階！",
                typicalPhrase: "「次は何をすればいいですか？」「どうしたらいいですか？」",
                perspective: "目の前の作業を覚えることに集中している状態",
                description: "まだ業務の全体像や選択肢が頭の中にないため、「これをやっていいですか？」と聞く手前にいる状態です。新しい環境や初めての仕事に挑戦するときは、誰もがここからスタートします！",
                strength: "変な自己流や思い込みがないため、正しい手順や基本の「型」を素直にぐんぐん吸収できる伸びしろたっぷりの状態です。",
                normalBalance: "今はまず「言われた通りにやってみる」ことが一番の近道！焦らず1つずつできることを増やしていきましょう。",
                nextHeading: "4級（ルーキー級）へランクアップする秘訣！",
                nextAdvice: "上司や先輩に聞く前に、間違っていてもいいので「自分ならこうするかも？」という仮の案を10秒だけ考えてみましょう。「何をすれば？」ではなく「〇〇しようと思いますが合っていますか？」と聞くだけで一気に4級へレベルアップします！",
                beforePhrase: "「次は何をすればいいですか？」",
                afterPhrase: "「次は〇〇の作業を進めようと思うのですが、合っていますか？」",
                bossTip: "丸投げせず「AとB、どっちからやる？」と2択を与えて選ばせると、自分で決める感覚が身につきます。"
            },
            {
                stage: 1,
                gradeName: "4級",
                fullTitle: "コツコツ確認のルーキー級",
                emoji: "🌱",
                subtitle: "「これ、やってもいいですか？」と1つずつ丁寧に確認できる堅実タイプ！",
                typicalPhrase: "「これ、やってもいいですか？」「この手順で大丈夫ですか？」",
                perspective: "目の前の1つの作業（点）がしっかり見えている状態",
                description: "自分なりの行動案を1つ持てるようになり、実行する前に「いいですか？」と確認をとれる段階です。コミュニケーションがスムーズで、ルールを正確に守ることができます。",
                strength: "素直さと積極性があり、勝手な判断による大きなミスを起こさないため、周囲から安心して仕事を任せてもらえる信頼感があります。",
                normalBalance: "とても安全で堅実な進め方です！少しずつ「全体のルール（枠）」にも目を向けると、確認の手間が減ってさらに動きやすくなります。",
                nextHeading: "3級（チャレンジャー級）へランクアップする秘訣！",
                nextAdvice: "目の前の1つの作業（点）だけでなく、「この仕事で絶対にやってはいけないこと（NGライン）は何だろう？」と『全体の枠』に意識を向けてみましょう。NGの境界線を知ることで、それ以外の範囲を自分の裁量で進められるようになります！",
                beforePhrase: "「この作業、このやり方で進めてもいいですか？」",
                afterPhrase: "「この件、これだけは『やってはいけない』というNGラインはありますか？」",
                bossTip: "「いいよ・ダメ」の結論だけでなく、「なぜOKなのか（判断の理由）」をセットで伝えると応用が利くようになります。"
            },
            {
                stage: 2,
                gradeName: "3級",
                fullTitle: "枠を広げるチャレンジャー級",
                emoji: "🚀",
                subtitle: "「これはやったらいけませんか？」と禁止事項を確認して動ける幅を広げるタイプ！",
                typicalPhrase: "「これはやったらいけませんか？」「〇〇以外はやってもいいですか？」",
                perspective: "動ける範囲（枠）を広げようと周囲を見渡し始めた状態",
                description: "基本に慣れ、「やっていいこと」を1つずつ聞くよりも、「やってはいけないこと（NGライン）」だけを確認して、自分の工夫や裁量でスピーディに進めようとする意欲的な段階です！",
                strength: "確認の回数を減らし、自分の判断で動ける範囲を広げられるため、仕事のスピード感と主体性がぐんと高まっています。",
                normalBalance: "動ける幅を広げる素晴らしいチャレンジ精神を持っています！さらに「自分なりのリスク予測」をセットにすると鬼に金棒です。",
                nextHeading: "2級（バランス級）へランクアップする秘訣！",
                nextAdvice: "「何がダメですか？」とNGの洗い出しを相手に任せるのではなく、「自分はこの2つが危ないと思うけど、他に抜けている視点はないか？」と自分の頭でリスクを言語化してみましょう。これで大事故を防ぎつつ最大の自由を手に入れられます！",
                beforePhrase: "「この件、私の判断で進めたらいけませんか？」",
                afterPhrase: "「〇〇のミスと△△の遅れには気をつけますが、他は進めていいですか？」",
                bossTip: "取り返しのつかない致命的なNG（安全・信用・お金・ルールなど）だけは最初に釘を刺し、小さな失敗は経験として見守りましょう。"
            },
            {
                stage: 3,
                gradeName: "2級",
                fullTitle: "リスク先読みのバランス級",
                emoji: "🧭",
                subtitle: "「〇〇に気をつければ進めていいですか？」と仮説と安全を両立できる実力派！",
                typicalPhrase: "「〇〇のリスクには気をつけますが、この方針で進めていいですか？」",
                perspective: "仕事全体の流れと、隠れた落とし穴（リスク）まで見渡せている状態",
                description: "過去の経験から「どこに地雷が埋まっているか」を自分で予測でき、自分のリスク認識を提示した上で、抜け漏れだけを上司にチェックしてもらう最も効率的で安全な状態です！",
                strength: "上司は「抜けている視点」だけを確認すれば済むため、確認コストが最小限になりつつ、大きな裁量と高い安全性を両立できています。",
                normalBalance: "行動力（裁量）とリスク察知力のバランスがバッチリ取れています！周囲からも「安心して任せられる人」と頼りにされているはずです。",
                nextHeading: "1級（自走マスター級）へランクアップする秘訣！",
                nextAdvice: "「ミスなく効率よくこなすこと」からさらに一歩視座を上げ、「そもそも何のためにこの仕事をするのか？ゴールを達成するためにもっと良い方法はないか？」と『目的』から逆算して提案してみましょう！",
                beforePhrase: "「〇〇に気をつけながら、従来の手順で進めていいですか？」",
                afterPhrase: "「〇〇の目的をより早く達成するため、今回は△△の方法で進めます（リスクは□□でカバーします）」",
                bossTip: "提示されたリスク認識の「抜け漏れ」だけを指摘し、細かい手順には口を出さず全面的に任せましょう。"
            },
            {
                stage: 4,
                gradeName: "1級",
                fullTitle: "ゴール逆算の自走マスター級",
                emoji: "👑",
                subtitle: "「〇〇の目的達成のため、この方法で進めます」と自走＆仕組み化できる達人！",
                typicalPhrase: "「〇〇の目的達成のため、この方法で進めました（進めます）」",
                perspective: "仕事の本来の目的からチーム全体の動きまで360度見えている状態",
                description: "業務の目的や背景まで完全に理解しており、リスクを自律的に管理しながら最適な手段を自ら選べる達人レベルです。事前の細かい許可は不要で、結果の共有のみで仕事が完結します！",
                strength: "圧倒的なスピードと高い成果を生み出し、組織全体の生産性を引き上げるリーダー的存在です。",
                normalBalance: "視野の広さ・リスク管理・自走力すべてが最高水準です！その知見をぜひ周囲のメンバーにも分けてあげてください。",
                nextHeading: "さらなる高み（チーム全体を底上げするステージ）へ！",
                nextAdvice: "あなた個人の自走力はすでに完成しています。次は「どうすれば5級〜3級のメンバーが迷わず、うっかりミスをせずに動けるか？」を考え、マニュアルやルール（安心できる枠）を作る側に回るとチーム全体が劇的に強くなります！",
                beforePhrase: "「〇〇の件、私の判断で進めて完了しました」",
                afterPhrase: "「〇〇の件を完了しました。次回から誰でも迷わず進められるよう、注意点もまとめておきました！」",
                bossTip: "実務は完全に任せ、他部署との調整などの障害排除や、後輩の育成・仕組みづくりを任せましょう。"
            }
        ];

        // ==========================================
        // 検定問題データ（全6問）
        // ==========================================
        const QUESTIONS = [
            {
                badge: "Q1. タスクの始め方",
                title: "新しい仕事や、少し前例と違うタスクを任されたとき、最初にどう動きますか？",
                options: [
                    { text: "何から手をつければいいか分からず、「まず何をすればいいですか？」と聞く", stage: 0 },
                    { text: "自分なりに考えた最初の1歩について、「これから始めてもいいですか？」と聞く", stage: 1 },
                    { text: "自由に進めたいので、「これだけはやってはいけないNGはありますか？」と聞く", stage: 2 },
                    { text: "「〇〇の点に気をつければ、この進め方で大丈夫ですか？」とリスクを添えて聞く", stage: 3 },
                    { text: "仕事の目的を確認した上で、進め方は自分で設計して要所で共有する", stage: 4 }
                ]
            },
            {
                badge: "Q2. 迷ったときの口癖",
                title: "進め方で少し迷ったとき、先輩や上司に一番近い聞き方はどれですか？",
                options: [
                    { text: "「ここで手が止まってしまったのですが、どうしたらいいですか？」", stage: 0 },
                    { text: "「ここは〇〇というやり方で進めてもいいですか？」", stage: 1 },
                    { text: "「ここは〇〇というやり方でやったらいけませんか？」", stage: 2 },
                    { text: "「〇〇のミスを防ぐため△△しようと思いますが、進めていいですか？」", stage: 3 },
                    { text: "「目的達成のため〇〇の方法に変更して進めます（進めました）」", stage: 4 }
                ]
            },
            {
                badge: "Q3. 失敗・トラブルの防ぎ方",
                title: "仕事で「失敗やトラブル」を防ぐために、普段どんなことを意識していますか？",
                options: [
                    { text: "何がミスにつながるのかまだよく分からないので、言われた通りにする", stage: 0 },
                    { text: "勝手に動いて怒られないよう、必ず事前に許可をとってから行動する", stage: 1 },
                    { text: "「禁止されていること（NG）」さえやらなければ大丈夫だと思って動いている", stage: 2 },
                    { text: "過去の経験から「ここが危なそう」と予測し、先回りして確認・対策する", stage: 3 },
                    { text: "本来の目的を損なうリスクを常に見極め、仕組みや手順自体を工夫している", stage: 4 }
                ]
            },
            {
                badge: "Q4. 予想外のケースへの対応",
                title: "マニュアルや普段の手順では対応できない「予想外のケース」が起きたらどうしますか？",
                options: [
                    { text: "自分では判断できないので、そのまま「どうすればいいですか？」と相談する", stage: 0 },
                    { text: "「今回はいつもの手順通りに進めてもいいですか？」と1つずつ指示を仰ぐ", stage: 1 },
                    { text: "「今回は例外なので、この手順は省略したらいけませんか？」と交渉・確認する", stage: 2 },
                    { text: "「例外対応のため〇〇のリスクがありますが、△△の対策をして進めていいですか？」と聞く", stage: 3 },
                    { text: "本来の目的から逆算して最適な対応を実行し、事後報告と再発防止策を共有する", stage: 4 }
                ]
            },
            {
                badge: "Q5. 理想の任され方",
                title: "上司や先輩から、どんな風に仕事を任せられるのが一番やりやすいですか？",
                options: [
                    { text: "次にやるべきことを1つずつ具体的に指示してもらえる状態", stage: 0 },
                    { text: "自分のやり方が合っているか、こまめにOKを出してもらえる状態", stage: 1 },
                    { text: "「ダメなこと」だけ最初に教えてもらい、あとは自由にやらせてもらえる状態", stage: 2 },
                    { text: "リスクの認識だけ最初にすり合わせて、途中の細かい進め方は任せてもらえる状態", stage: 3 },
                    { text: "達成すべきゴール（目的）だけ共有され、手段や仕組みづくりまで一任される状態", stage: 4 }
                ]
            },
            {
                badge: "Q6. 報告・完了のスタイル",
                title: "仕事がひと段落したときの報告スタイルに一番近いものはどれですか？",
                options: [
                    { text: "「終わりました。次は何をすればいいですか？」と次の指示を待つ", stage: 0 },
                    { text: "「指示された通りここまで終わりました。次に進んでいいですか？」と確認する", stage: 1 },
                    { text: "「NG事項に気をつけて進めました！確認お願いします」と報告する", stage: 2 },
                    { text: "「懸念していた〇〇も問題なくクリアし、予定通り完了しました」と報告する", stage: 3 },
                    { text: "「〇〇の目的を達成しました。次回さらに効率化する案もまとめています」と共有する", stage: 4 }
                ]
            }
        ];

        // 口癖ランクアップ辞典データ
        const DICTIONARY_ITEMS = [
            {
                levelTag: "5級 ➔ 4級 へのランクアップ",
                situation: "何から手をつければいいか迷ったとき",
                before: "「次は何をすればいいですか？」",
                after: "「次は〇〇の作業を進めようと思うのですが、合っていますか？」",
                why: "「答え」を丸ごと聞くのではなく、間違っていてもいいので「自分の仮案」を1つ添えるだけで、相手はYes/Noで即答でき、主体性が一気に伝わります。"
            },
            {
                levelTag: "4級 ➔ 3級 へのランクアップ",
                situation: "毎回「いいですか？」と聞く手間を減らしたいとき",
                before: "「この作業、このやり方で進めてもいいですか？」",
                after: "「この件、基本的には私の判断で進めたいのですが、これだけは『やってはいけない』というNGラインはありますか？」",
                why: "「点」の許可ではなく「NGの枠（境界線）」を聞き出すことで、それ以外の広い裁量を一発で手に入れられ、仕事のスピードが劇的に上がります。"
            },
            {
                levelTag: "3級 ➔ 2級 へのランクアップ（★最重要）",
                situation: "裁量を広げつつ、うっかり大事故を防ぎたいとき",
                before: "「これはやったらいけませんか？」",
                after: "「〇〇のミスと△△の遅れには気をつけますが、他に抜けている視点や注意点はありますか？」",
                why: "「何がダメか」を相手に丸投げすると、自分の想像外の地雷を踏む危険があります。自分が認識しているリスクを先に提示して「穴埋め」してもらうのが最強の防衛策です！"
            },
            {
                levelTag: "2級 ➔ 1級 へのランクアップ",
                situation: "より良いやり方を提案して自走したいとき",
                before: "「〇〇に気をつけながら、従来の手順で進めていいですか？」",
                after: "「〇〇の目的をより早く達成するため、今回は△△の方法で進めます（リスクは□□でカバーします）」",
                why: "「やり方の許可」から「目的達成のための宣言」へ視座を上げることで、相手からの信頼が最大化され、チームを牽引する存在になれます。"
            }
        ];

        // ==========================================
        // 状態管理
        // ==========================================
        let userInfo = { nickname: "", jobType: "", careerLevel: "", experience: "" };
        let currentIdx = 0;
        let answers = new Array(QUESTIONS.length).fill(null);
        let shareTextCache = "";

        window.onload = function() {
            renderLevelsMap();
            renderDictionary();
            loadDistributionStats();
        };

        // ==========================================
        // GAS API（fetch）から受検分布データ取得・描画
        // ==========================================
        async function loadDistributionStats() {
            const totalBadge = document.getElementById('dist-total-badge');
            const container = document.getElementById('dist-chart-container');

            if (!GAS_API_URL || GAS_API_URL.indexOf("http") !== 0) {
                renderDistributionChart({
                    total: 0,
                    counts: { '1級': 0, '2級': 0, '3級': 0, '4級': 0, '5級': 0 }
                });
                return;
            }

            try {
                const res = await fetch(GAS_API_URL, { method: 'GET' });
                const stats = await res.json();
                renderDistributionChart(stats);
            } catch (err) {
                totalBadge.textContent = "集計データ待機中";
                container.innerHTML = '<div class="text-xs text-slate-500 text-center py-2">受検完了後にスプレッドシートへ自動集計されます。</div>';
            }
        }

        function renderDistributionChart(stats) {
            const totalBadge = document.getElementById('dist-total-badge');
            const container = document.getElementById('dist-chart-container');
            const total = stats.total || 0;

            totalBadge.textContent = `累計受検者：${total} 名`;

            if (total === 0) {
                container.innerHTML = `
                    <div class="bg-white/80 rounded-xl p-3.5 text-center border border-amber-100">
                        <p class="text-xs sm:text-sm font-bold text-slate-600">🎉 まだ受検データがありません！</p>
                        <p class="text-xs text-slate-500 mt-1">あなたが最初の受検者になると、ここにみんなの分布グラフが表示されます。</p>
                    </div>
                `;
                return;
            }

            container.innerHTML = '';
            for (let i = 4; i >= 0; i--) {
                const g = GRADES[i];
                const count = stats.counts[g.gradeName] || 0;
                const pct = Math.round((count / total) * 100);

                const row = document.createElement('div');
                row.className = 'space-y-1';
                row.innerHTML = `
                    <div class="flex justify-between items-center text-xs font-bold text-slate-700">
                        <span>${g.emoji} ${g.gradeName}（${g.fullTitle}）</span>
                        <span class="text-amber-900">${count}名（${pct}%）</span>
                    </div>
                    <div class="w-full bg-white rounded-full h-2.5 overflow-hidden border border-amber-200/60">
                        <div class="bg-gradient-to-r from-amber-400 to-orange-400 h-2.5 rounded-full transition-all duration-700" style="width: ${pct}%"></div>
                    </div>
                `;
                container.appendChild(row);
            }
        }

        // ==========================================
        // タブ切り替え
        // ==========================================
        function switchTab(tab) {
            const views = {
                test: document.getElementById('view-test'),
                levels: document.getElementById('view-levels'),
                dict: document.getElementById('view-dict')
            };
            const tabs = {
                test: document.getElementById('tab-test'),
                levels: document.getElementById('tab-levels'),
                dict: document.getElementById('tab-dict')
            };

            const activeClass = "flex-1 md:flex-none px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold transition-all bg-amber-500 text-white shadow-sm";
            const inactiveClass = "flex-1 md:flex-none px-3.5 py-2 rounded-xl text-xs sm:text-sm font-bold text-amber-900/70 hover:text-amber-950 transition-all";

            Object.keys(views).forEach(key => {
                if (key === tab) {
                    views[key].classList.remove('hidden');
                    tabs[key].className = activeClass;
                } else {
                    views[key].classList.add('hidden');
                    tabs[key].className = inactiveClass;
                }
            });
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==========================================
        // 検定フロー
        // ==========================================
        function handleStartSubmit(e) {
            e.preventDefault();
            const nick = document.getElementById('input-nickname').value.trim();
            if (!nick) return;

            userInfo.nickname = nick;
            userInfo.jobType = document.getElementById('input-job').value;
            userInfo.careerLevel = document.getElementById('input-career').value;
            userInfo.experience = document.getElementById('input-experience').value;

            currentIdx = 0;
            answers = new Array(QUESTIONS.length).fill(null);
            document.getElementById('screen-intro').classList.add('hidden');
            document.getElementById('screen-result').classList.add('hidden');
            document.getElementById('screen-quiz').classList.remove('hidden');
            renderQuestion();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function backToIntro() {
            document.getElementById('screen-result').classList.add('hidden');
            document.getElementById('screen-quiz').classList.add('hidden');
            document.getElementById('screen-intro').classList.remove('hidden');
            loadDistributionStats();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function renderQuestion() {
            const q = QUESTIONS[currentIdx];
            const total = QUESTIONS.length;
            const pct = Math.round(((currentIdx + 1) / total) * 100);

            document.getElementById('q-progress-text').textContent = `第 ${currentIdx + 1} 問 / 全 ${total} 問`;
            document.getElementById('q-progress-pct').textContent = `${pct}%`;
            document.getElementById('q-progress-bar').style.width = `${pct}%`;
            document.getElementById('q-badge').textContent = q.badge;
            document.getElementById('q-title').textContent = q.title;

            document.getElementById('btn-back').disabled = (currentIdx === 0);

            const container = document.getElementById('q-options');
            container.innerHTML = '';

            const shufflePatterns = [
                [1, 2, 0, 3, 4],
                [2, 1, 3, 0, 4],
                [1, 3, 2, 4, 0],
                [0, 2, 1, 3, 4],
                [2, 0, 1, 4, 3],
                [1, 2, 3, 0, 4]
            ];
            const order = shufflePatterns[currentIdx % shufflePatterns.length];
            const labels = ['A', 'B', 'C', 'D', 'E'];

            order.forEach((optIndex, displayIndex) => {
                const opt = q.options[optIndex];
                const selected = answers[currentIdx] === opt.stage;

                const btn = document.createElement('button');
                btn.type = 'button';
                btn.onclick = () => handleSelect(opt.stage);
                btn.className = `w-full text-left p-4 sm:p-5 rounded-2xl border-2 transition-all flex items-start gap-3.5 group ${
                    selected
                    ? 'border-teal-500 bg-teal-50/80 text-teal-950 shadow-sm'
                    : 'border-slate-200/90 hover:border-amber-400 hover:bg-amber-50/40 text-slate-700'
                }`;

                btn.innerHTML = `
                    <span class="w-7 h-7 rounded-xl flex-shrink-0 flex items-center justify-center text-xs font-extrabold transition-colors ${
                        selected
                        ? 'bg-teal-500 text-white'
                        : 'bg-amber-100/80 text-amber-800 group-hover:bg-amber-400 group-hover:text-white'
                    }">
                        ${labels[displayIndex]}
                    </span>
                    <span class="text-sm sm:text-base font-bold leading-snug pt-0.5">${opt.text}</span>
                `;
                container.appendChild(btn);
            });
        }

        function handleSelect(stage) {
            answers[currentIdx] = stage;
            renderQuestion();

            setTimeout(() => {
                if (currentIdx < QUESTIONS.length - 1) {
                    currentIdx++;
                    renderQuestion();
                } else {
                    showResult();
                }
            }, 220);
        }

        function goPrevQuestion() {
            if (currentIdx > 0) {
                currentIdx--;
                renderQuestion();
            }
        }

        // ==========================================
        // スコア計算＆認定証表示＆GAS APIへのPOST送信
        // ==========================================
        async function showResult() {
            const scores = [0, 0, 0, 0, 0];
            answers.forEach(st => {
                scores[st] += 3;
                if (st - 1 >= 0) scores[st - 1] += 1;
                if (st + 1 <= 4) scores[st + 1] += 1;
            });

            let maxScore = -1;
            let bestStage = 0;
            for (let i = 0; i < scores.length; i++) {
                if (scores[i] >= maxScore) {
                    maxScore = scores[i];
                    bestStage = i;
                }
            }

            const gradeData = GRADES[bestStage];

            const autonomyScore = answers[1] + answers[4];
            const riskScore = answers[2] + answers[3];
            const hasBlindSpotWarning = (bestStage === 2) || ((autonomyScore - riskScore) >= 2);

            document.getElementById('screen-quiz').classList.add('hidden');
            document.getElementById('screen-result').classList.remove('hidden');

            document.getElementById('res-user-meta').textContent = `${userInfo.jobType} / ${userInfo.careerLevel} / 経験：${userInfo.experience}`;
            document.getElementById('res-user-name').textContent = userInfo.nickname;

            document.getElementById('res-emoji').textContent = gradeData.emoji;
            document.getElementById('res-grade-pill').textContent = `認定：${gradeData.gradeName}`;
            document.getElementById('res-title').textContent = gradeData.fullTitle;
            document.getElementById('res-subtitle').textContent = gradeData.subtitle;
            document.getElementById('res-desc').textContent = gradeData.description;
            document.getElementById('res-strength').textContent = gradeData.strength;

            const balanceBox = document.getElementById('res-balance-box');
            const balanceTitle = document.getElementById('res-balance-title');
            const balanceText = document.getElementById('res-balance-text');

            if (hasBlindSpotWarning) {
                balanceBox.className = "bg-amber-50 border-2 border-amber-400 rounded-2xl p-5 shadow-sm";
                balanceTitle.innerHTML = `<span class="text-xl">💡</span> 視野のバランスチェック：うっかり見落とし注意報！`;
                balanceText.textContent = "行動力や自由度を求めるパワーが素晴らしい反面、まだ見えていない「隠れた落とし穴（リスク）」を見落とす可能性が少し高めです！確認するときに「〇〇には気をつけますが〜」と一言添えるだけで、大事故を防いで一気に2級へランクアップできますよ！";
            } else {
                balanceBox.className = "bg-sky-50/80 border-2 border-sky-200 rounded-2xl p-5";
                balanceTitle.innerHTML = `<span class="text-xl">🔭</span> 視野のバランスチェック：ナイスバランス！`;
                balanceText.textContent = gradeData.normalBalance;
            }

            document.getElementById('res-next-heading').textContent = gradeData.nextHeading;
            document.getElementById('res-next-advice').textContent = gradeData.nextAdvice;
            document.getElementById('res-before').textContent = gradeData.beforePhrase;
            document.getElementById('res-after').textContent = gradeData.afterPhrase;

            const chartContainer = document.getElementById('res-chart');
            chartContainer.innerHTML = '';

            for (let i = 4; i >= 0; i--) {
                const g = GRADES[i];
                const pct = maxScore > 0 ? Math.round((scores[i] / maxScore) * 100) : 0;
                const isBest = (i === bestStage);

                const row = document.createElement('div');
                row.className = 'space-y-1';
                row.innerHTML = `
                    <div class="flex justify-between items-center text-xs ${isBest ? 'font-extrabold text-teal-800' : 'font-medium text-slate-600'}">
                        <span>${g.emoji} ${g.gradeName}（${g.fullTitle}） ${isBest ? '★認定' : ''}</span>
                        <span>${pct}%</span>
                    </div>
                    <div class="w-full bg-slate-200/70 rounded-full h-2.5 overflow-hidden">
                        <div class="${isBest ? 'bg-gradient-to-r from-amber-400 to-teal-500' : 'bg-slate-400/70'} h-2.5 rounded-full transition-all duration-700" style="width: ${pct}%"></div>
                    </div>
                `;
                chartContainer.appendChild(row);
            }

            shareTextCache = `🎓【仕事の進め方＆視野の広さ検定】\n` +
                `${userInfo.nickname}さんの認定結果は…\n` +
                `${gradeData.emoji}『${gradeData.gradeName}：${gradeData.fullTitle}』でした！\n\n` +
                `💬 ランクアップの言い換え：\n` +
                `Before：${gradeData.beforePhrase}\n` +
                `After ：${gradeData.afterPhrase}`;

            // GAS API へ POST 送信してスプレッドシートへ自動記録
            const scoreDetailStr = scores.map((s, idx) => `${5 - idx}級:${s}点`).join(' / ');
            const statusBar = document.getElementById('save-status-bar');
            const payload = {
                nickname: userInfo.nickname,
                jobType: userInfo.jobType,
                careerLevel: userInfo.careerLevel,
                experience: userInfo.experience,
                rankTitle: `${gradeData.gradeName}：${gradeData.fullTitle}`,
                hasAlert: hasBlindSpotWarning,
                scoreDetail: scoreDetailStr
            };

            if (GAS_API_URL && GAS_API_URL.indexOf("http") === 0) {
                statusBar.textContent = "⏳ スプレッドシートに認定結果を記録中...";
                statusBar.className = "text-center text-xs font-bold py-2 px-4 rounded-full bg-amber-100 text-amber-800 max-w-md mx-auto";
                try {
                    await fetch(GAS_API_URL, {
                        method: 'POST',
                        mode: 'no-cors',
                        headers: { 'Content-Type': 'text/plain;charset=utf-8' },
                        body: JSON.stringify(payload)
                    });
                    statusBar.textContent = "✅ スプレッドシートに認定結果を記録しました！";
                    statusBar.className = "text-center text-xs font-bold py-2 px-4 rounded-full bg-emerald-100 text-emerald-800 max-w-md mx-auto";
                } catch (err) {
                    statusBar.textContent = "⚠️ 通信エラーが発生しました（画面の認定証は有効です）";
                    statusBar.className = "text-center text-xs font-bold py-2 px-4 rounded-full bg-rose-100 text-rose-700 max-w-md mx-auto";
                }
            } else {
                statusBar.textContent = "📝 API URL未設定（GAS_API_URLを設定するとシートに記録されます）";
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // ==========================================
        // 5級〜1級一覧＆口癖辞典の描画
        // ==========================================
        function renderLevelsMap() {
            const container = document.getElementById('levels-list-container');
            container.innerHTML = '';

            for (let i = 4; i >= 0; i--) {
                const g = GRADES[i];
                const card = document.createElement('div');
                card.className = "rounded-2xl border-2 border-slate-100 bg-slate-50/60 p-5 hover:border-amber-300 transition-all";
                
                const badgeTag = i === 2 
                    ? `<span class="px-2.5 py-0.5 bg-amber-100 text-amber-800 text-xs font-extrabold rounded-full">💡 見落とし注意フェーズ</span>`
                    : i === 3
                    ? `<span class="px-2.5 py-0.5 bg-teal-100 text-teal-800 text-xs font-extrabold rounded-full">✨ 安全＆効率の黄金バランス</span>`
                    : '';

                card.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                        <div class="flex items-center gap-3">
                            <span class="text-3xl">${g.emoji}</span>
                            <div>
                                <span class="text-xs font-extrabold text-amber-600">${g.gradeName}</span>
                                <h3 class="text-base sm:text-lg font-extrabold text-slate-800">${g.fullTitle}</h3>
                            </div>
                        </div>
                        ${badgeTag}
                    </div>
                    <div class="space-y-2.5 pl-0 sm:pl-11">
                        <div class="bg-white px-3.5 py-2 rounded-xl border border-slate-200/80 text-xs sm:text-sm font-bold text-slate-700">
                            💬 よくある口癖：${g.typicalPhrase}
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${g.description}</p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs pt-1">
                            <div class="bg-white p-2.5 rounded-xl border border-slate-100 text-slate-600">
                                <span class="font-bold text-slate-800">🔭 視野の広さ：</span>${g.perspective}
                            </div>
                            <div class="bg-white p-2.5 rounded-xl border border-slate-100 text-slate-600">
                                <span class="font-bold text-teal-700">🤝 先輩・上司のサポート術：</span>${g.bossTip}
                            </div>
                        </div>
                    </div>
                `;
                container.appendChild(card);

                if (i > 0) {
                    const arrow = document.createElement('div');
                    arrow.className = "text-center text-amber-400 font-bold text-sm";
                    arrow.textContent = "▲ ステップアップ ▲";
                    container.appendChild(arrow);
                }
            }
        }

        function renderDictionary() {
            const container = document.getElementById('dict-cards-container');
            container.innerHTML = '';

            DICTIONARY_ITEMS.forEach((item) => {
                const card = document.createElement('div');
                card.className = "rounded-2xl border-2 border-teal-100 bg-teal-50/30 p-5 sm:p-6 space-y-3.5";
                card.innerHTML = `
                    <div class="flex flex-wrap items-center justify-between gap-2">
                        <span class="px-3 py-1 bg-teal-600 text-white text-xs font-extrabold rounded-lg">${item.levelTag}</span>
                        <span class="text-xs font-bold text-slate-500">場面：${item.situation}</span>
                    </div>
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-3 items-stretch">
                        <div class="bg-white p-4 rounded-xl border border-slate-200">
                            <span class="inline-block text-[11px] font-bold px-2 py-0.5 bg-slate-200 text-slate-600 rounded mb-1.5">これまでの口癖</span>
                            <p class="text-sm font-bold text-slate-600">${item.before}</p>
                        </div>
                        <div class="bg-white p-4 rounded-xl border-2 border-teal-400 relative">
                            <div class="flex justify-between items-center mb-1.5">
                                <span class="inline-block text-[11px] font-bold px-2 py-0.5 bg-teal-600 text-white rounded">ランクアップフレーズ</span>
                                <button onclick="copyPhrase('${item.after}')" class="text-xs font-bold text-teal-700 hover:text-teal-900 bg-teal-50 px-2.5 py-1 rounded-lg">
                                    📋 コピー
                                </button>
                            </div>
                            <p class="text-sm font-extrabold text-teal-950">${item.after}</p>
                        </div>
                    </div>
                    <p class="text-xs sm:text-sm text-slate-600 bg-white/80 p-3.5 rounded-xl border border-teal-100/80 leading-relaxed">
                        <strong class="text-teal-800">💡 なぜ効くの？：</strong>${item.why}
                    </p>
                `;
                container.appendChild(card);
            });
        }

        // ==========================================
        // クリップボードコピー＆トースト
        // ==========================================
        function copyToClipboard(text, toastMessage) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
                showToast(toastMessage);
            } catch (e) {
                showToast('コピーに失敗しました');
            }
            document.body.removeChild(textarea);
        }

        function copyShareText() {
            if (!shareTextCache) return;
            copyToClipboard(shareTextCache, '検定結果をコピーしました！NOTEやSNSに貼り付けてね');
        }

        function copyPhrase(phrase) {
            copyToClipboard(phrase, 'フレーズをコピーしました！');
        }

        let toastTimeout = null;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-msg').textContent = msg;
            toast.classList.remove('translate-y-24', 'opacity-0');
            if (toastTimeout) clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('translate-y-24', 'opacity-0');
            }, 3000);
        }
    </script>
</body>
</html>
