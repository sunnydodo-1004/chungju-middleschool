
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>충중 학교통(通) - 모바일 소통 플랫폼</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #e2e8f0;
            -webkit-tap-highlight-color: transparent;
        }
        .fade-in {
            animation: fadeIn 0.25s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .progress-bar {
            transition: width 0.6s cubic-bezier(0.22, 1, 0.36, 1);
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex justify-center">

    <!-- 모바일 앱 프레임 컨테이너 (최대 너비 480px 고정, 모바일 풀스크린 대응) -->
    <div class="w-full max-w-[480px] bg-slate-50 min-h-screen shadow-2xl flex flex-col relative overflow-x-hidden border-x border-slate-200/80">

        <!-- 토스트 알림 배너 -->
        <div id="toastBanner" class="fixed top-4 left-1/2 -translate-x-1/2 z-50 hidden items-center gap-2 bg-slate-900/95 text-white text-xs font-bold px-4 py-3 rounded-2xl shadow-lg max-w-[90vw]">
            <span id="toastText">등록이 완료되었습니다.</span>
        </div>

        <!-- 상단 모바일 앱 헤더 -->
        <header class="bg-white/95 backdrop-blur-md border-b border-slate-200 sticky top-0 z-30">
            <div class="px-4 py-3 flex items-center justify-between gap-2">
                <div class="flex items-center gap-2.5">
                    <div class="bg-indigo-600 text-white p-2 rounded-xl shadow-xs">
                        <i data-lucide="school" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h1 class="font-extrabold text-base tracking-tight text-slate-900 leading-tight">충중 학교통(通)</h1>
                        <p class="text-[11px] text-slate-500">학생과 학교가 통하는 소통 창구</p>
                    </div>
                </div>

                <!-- 담당자(관리자) 모드 전환 버튼 -->
                <div class="flex items-center gap-1.5">
                    <span id="adminBadge" class="hidden items-center gap-1 bg-indigo-100 text-indigo-700 text-[10px] font-bold px-2 py-1 rounded-full">
                        <i data-lucide="shield-check" class="w-3 h-3"></i>
                        담당자
                    </span>
                    <button id="toggleAdminBtn" type="button" class="inline-flex items-center gap-1 text-xs font-bold px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 active:bg-slate-100 text-slate-700 transition cursor-pointer">
                        <i data-lucide="lock" id="adminLockIcon" class="w-3.5 h-3.5 text-slate-500"></i>
                        <span id="adminBtnText">담당자 로그인</span>
                    </button>
                </div>
            </div>

            <!-- 담당자 로그인 시에만 보이는 전용 탭 내비게이션 -->
            <div id="adminNavTabs" class="hidden border-t border-slate-100 bg-slate-50/80 px-2">
                <div class="grid grid-cols-3 text-center">
                    <button type="button" data-tab="board" class="tab-btn py-2.5 px-1 text-xs font-bold border-b-2 border-indigo-600 text-indigo-600 flex items-center justify-center gap-1 cursor-pointer">
                        <i data-lucide="message-square" class="w-3.5 h-3.5"></i>
                        건의 현황판
                    </button>
                    <button type="button" data-tab="stats" class="tab-btn py-2.5 px-1 text-xs font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 flex items-center justify-center gap-1 cursor-pointer">
                        <i data-lucide="bar-chart-3" class="w-3.5 h-3.5"></i>
                        분야별 통계
                    </button>
                    <button type="button" data-tab="guide" class="tab-btn py-2.5 px-1 text-xs font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 flex items-center justify-center gap-1 cursor-pointer">
                        <i data-lucide="info" class="w-3.5 h-3.5"></i>
                        운영 가이드
                    </button>
                </div>
            </div>
        </header>

        <!-- 메인 컨텐츠 컨테이너 -->
        <main class="flex-1 px-4 py-5 space-y-6">

            <!-- ============================================== -->
            <!-- TAB 1: 건의하기 & 실시간 현황판 (기본 학생 화면) -->
            <!-- ============================================== -->
            <div id="tab-board" class="space-y-6 fade-in">
                
                <!-- 모바일 상단 안내 카드 -->
                <div class="bg-gradient-to-br from-indigo-600 to-blue-600 rounded-2xl p-4 text-white shadow-sm">
                    <div class="flex items-center justify-between mb-1.5">
                        <span class="inline-block bg-white/20 text-white text-[10px] font-bold px-2.5 py-0.5 rounded-full">충주중학교 학생자치 소통창구</span>
                        <span id="syncStatusText" class="text-[10px] font-bold text-emerald-300 flex items-center gap-1">
                            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                            실시간 연동
                        </span>
                    </div>
                    <h2 class="text-base font-extrabold leading-snug">충중 학교통(通)</h2>
                    <p class="text-indigo-100 text-xs mt-1 leading-relaxed">
                        우리학교 학생들의 소중한 의견을 기다립니다
                    </p>
                </div>

                <!-- 1. 건의사항 입력 폼 카드 -->
                <section class="bg-white rounded-2xl shadow-xs border border-slate-200 p-4">
                    <div class="flex items-center gap-2 pb-3 mb-4 border-b border-slate-100">
                        <span class="bg-indigo-100 text-indigo-700 text-[11px] font-bold px-2 py-0.5 rounded-md">새 건의</span>
                        <h3 class="font-bold text-slate-800 text-sm">건의사항 작성하기</h3>
                    </div>

                    <form id="suggestionForm" class="space-y-4">
                        <!-- 작성자 정보 -->
                        <div>
                            <div class="flex items-center gap-1.5 mb-2">
                                <span class="w-4 h-4 rounded-full bg-indigo-600 text-white text-[10px] font-bold flex items-center justify-center">1</span>
                                <h4 class="font-bold text-xs text-slate-700">작성자 정보</h4>
                            </div>
                            <div class="grid grid-cols-3 gap-2">
                                <div>
                                    <label for="grade" class="block text-[11px] font-semibold text-slate-600 mb-1">학년 <span class="text-rose-500">*</span></label>
                                    <select id="grade" required class="w-full rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-2.5 text-xs font-semibold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                                        <option value="" disabled selected>선택</option>
                                        <option value="1학년">1학년</option>
                                        <option value="2학년">2학년</option>
                                        <option value="3학년">3학년</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="classNum" class="block text-[11px] font-semibold text-slate-600 mb-1">반 (1~6) <span class="text-rose-500">*</span></label>
                                    <select id="classNum" required class="w-full rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-2.5 text-xs font-semibold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                                        <option value="" disabled selected>선택</option>
                                        <option value="1반">1반</option>
                                        <option value="2반">2반</option>
                                        <option value="3반">3반</option>
                                        <option value="4반">4반</option>
                                        <option value="5반">5반</option>
                                        <option value="6반">6반</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="studentName" class="block text-[11px] font-semibold text-slate-600 mb-1">이름 <span class="text-rose-500">*</span></label>
                                    <input type="text" id="studentName" placeholder="홍길동" required maxlength="10" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-2.5 py-2.5 text-xs font-semibold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                                </div>
                            </div>
                        </div>

                        <!-- 건의 분야 선택 -->
                        <div>
                            <div class="flex items-center gap-1.5 mb-2">
                                <span class="w-4 h-4 rounded-full bg-indigo-600 text-white text-[10px] font-bold flex items-center justify-center">2</span>
                                <h4 class="font-bold text-xs text-slate-700">건의 분야 선택</h4>
                            </div>
                            <div class="space-y-2.5">
                                <div>
                                    <label for="mainCategory" class="block text-[11px] font-semibold text-slate-600 mb-1">대분류 <span class="text-rose-500">*</span></label>
                                    <select id="mainCategory" required class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2.5 text-xs font-semibold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                                        <option value="" disabled selected>대분류를 선택하세요</option>
                                        <option value="급식 및 매점">🍱 급식 및 매점</option>
                                        <option value="시설 및 환경">🏫 시설 및 환경</option>
                                        <option value="수업 및 학습">📚 수업 및 학습</option>
                                        <option value="교칙 및 학생생활">👔 교칙 및 학생생활</option>
                                        <option value="학생자치 및 행사">🎉 학생자치 및 행사</option>
                                        <option value="기타 및 칭찬해요">💡 기타 및 칭찬해요</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="subCategory" class="block text-[11px] font-semibold text-slate-600 mb-1">소분류 <span class="text-rose-500">*</span></label>
                                    <select id="subCategory" required disabled class="w-full rounded-xl border border-slate-200 bg-slate-100 px-3 py-2.5 text-xs font-semibold text-slate-500 focus:bg-white focus:border-indigo-500 outline-none disabled:cursor-not-allowed">
                                        <option value="" disabled selected>대분류를 먼저 선택해주세요</option>
                                    </select>
                                </div>
                            </div>
                        </div>

                        <!-- 건의 상세 내용 -->
                        <div>
                            <div class="flex items-center gap-1.5 mb-2">
                                <span class="w-4 h-4 rounded-full bg-indigo-600 text-white text-[10px] font-bold flex items-center justify-center">3</span>
                                <h4 class="font-bold text-xs text-slate-700">건의 내용 작성</h4>
                            </div>
                            <div class="space-y-2.5">
                                <div>
                                    <label for="title" class="block text-[11px] font-semibold text-slate-600 mb-1">건의 제목 <span class="text-rose-500">*</span></label>
                                    <input type="text" id="title" placeholder="건의할 핵심 내용을 한 줄로 적어주세요" required maxlength="60" class="w-full rounded-xl border border-slate-200 bg-slate-50 px-3 py-2.5 text-xs font-semibold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                                </div>
                                <div>
                                    <div class="flex justify-between items-center mb-1">
                                        <label for="content" class="block text-[11px] font-semibold text-slate-600">상세 내용 <span class="text-rose-500">*</span></label>
                                        <span id="charCount" class="text-[11px] text-slate-400">0 / 500자</span>
                                    </div>
                                    <textarea id="content" rows="3" maxlength="500" required placeholder="구체적인 상황이나 바라는 점을 자세히 적어주세요." class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-xs text-slate-800 focus:bg-white focus:border-indigo-500 outline-none resize-none leading-relaxed"></textarea>
                                </div>
                            </div>
                        </div>

                        <!-- 제출 버튼 -->
                        <div class="pt-1">
                            <button type="submit" class="w-full bg-amber-400 hover:bg-amber-500 active:scale-[0.99] text-slate-900 font-extrabold py-3.5 px-5 rounded-xl shadow-sm transition flex items-center justify-center gap-2 text-sm cursor-pointer">
                                <i data-lucide="send" class="w-4 h-4"></i>
                                <span>제출하기 (게시판 등록)</span>
                            </button>
                        </div>
                    </form>
                </section>

                <!-- 2. 실시간 건의 현황 및 피드백 게시판 -->
                <section class="space-y-3">
                    <div class="flex items-center justify-between">
                        <h3 class="text-sm font-extrabold text-slate-900 flex items-center gap-1.5">
                            <i data-lucide="list-checks" class="w-4 h-4 text-indigo-600"></i>
                            실시간 건의 현황판
                            <span id="totalBadgeCount" class="bg-indigo-100 text-indigo-700 text-[11px] font-bold px-2 py-0.5 rounded-full">0건</span>
                        </h3>
                    </div>

                    <!-- 모바일 2열 필터 컨트롤 -->
                    <div class="grid grid-cols-2 gap-2">
                        <select id="filterCategory" class="rounded-xl border border-slate-200 bg-white px-2.5 py-2 text-xs font-semibold text-slate-700 outline-none focus:border-indigo-500">
                            <option value="ALL">전체 대분류</option>
                            <option value="급식 및 매점">🍱 급식 및 매점</option>
                            <option value="시설 및 환경">🏫 시설 및 환경</option>
                            <option value="수업 및 학습">📚 수업 및 학습</option>
                            <option value="교칙 및 학생생활">👔 교칙 및 학생생활</option>
                            <option value="학생자치 및 행사">🎉 학생자치 및 행사</option>
                            <option value="기타 및 칭찬해요">💡 기타 및 칭찬해요</option>
                        </select>
                        <select id="filterStatus" class="rounded-xl border border-slate-200 bg-white px-2.5 py-2 text-xs font-semibold text-slate-700 outline-none focus:border-indigo-500">
                            <option value="ALL">전체 진행 상태</option>
                            <option value="접수대기">⚪ 접수대기</option>
                            <option value="검토중">🟡 검토중</option>
                            <option value="완료">🟢 완료</option>
                            <option value="보류">🔴 보류</option>
                        </select>
                    </div>

                    <!-- 건의 카드 리스트 영역 -->
                    <div id="suggestionList" class="space-y-3 pb-6">
                        <!-- JS로 동적 렌더링 -->
                    </div>
                </section>
            </div>

            <!-- ============================================== -->
            <!-- TAB 2: 분야별 건의 통계 대시보드 (담당자 전용) -->
            <!-- ============================================== -->
            <div id="tab-stats" class="hidden space-y-4 fade-in pb-6">
                <!-- 요약 카드 2x2 -->
                <div class="grid grid-cols-2 gap-2.5">
                    <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
                        <p class="text-[11px] font-semibold text-slate-500">총 접수 건의</p>
                        <p id="statTotal" class="text-xl font-extrabold text-slate-900 mt-0.5">0건</p>
                    </div>
                    <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
                        <p class="text-[11px] font-semibold text-amber-600">🟡 검토중</p>
                        <p id="statReviewing" class="text-xl font-extrabold text-amber-600 mt-0.5">0건</p>
                    </div>
                    <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
                        <p class="text-[11px] font-semibold text-emerald-600">🟢 처리 완료</p>
                        <p id="statCompleted" class="text-xl font-extrabold text-emerald-600 mt-0.5">0건</p>
                    </div>
                    <div class="bg-white rounded-2xl border border-slate-200 p-3.5 shadow-xs">
                        <p class="text-[11px] font-semibold text-rose-600">🔴 보류 / 대기</p>
                        <p id="statPendingOrHold" class="text-xl font-extrabold text-slate-700 mt-0.5">0건</p>
                    </div>
                </div>

                <!-- 대분류별 건의 분포 시각화 차트 -->
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs space-y-4">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
                        <div>
                            <h3 class="font-bold text-slate-900 text-sm">대분류별 건의 접수 현황</h3>
                            <p class="text-[11px] text-slate-500 mt-0.5">분야별 학생 의견 비율입니다.</p>
                        </div>
                        <span class="text-[10px] font-bold text-indigo-600 bg-indigo-50 px-2.5 py-1 rounded-full">실시간</span>
                    </div>

                    <div id="categoryStatsChart" class="space-y-3.5">
                        <!-- JS로 그래프 렌더링 -->
                    </div>
                </div>

                <!-- 학년별 참여 통계 -->
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs space-y-3">
                    <h3 class="font-bold text-slate-900 text-sm">학년별 참여 현황</h3>
                    <div id="gradeStatsContainer" class="grid grid-cols-3 gap-2">
                        <!-- JS로 렌더링 -->
                    </div>
                </div>
            </div>

            <!-- ============================================== -->
            <!-- TAB 3: 운영 · 인계 가이드 (담당자 전용) -->
            <!-- ============================================== -->
            <div id="tab-guide" class="hidden space-y-4 fade-in pb-6">
                <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs space-y-4">
                    <div class="border-b border-slate-100 pb-3">
                        <span class="bg-indigo-100 text-indigo-700 text-[10px] font-bold px-2 py-0.5 rounded-md">담당자 전용 매뉴얼</span>
                        <h2 class="text-base font-extrabold text-slate-900 mt-1.5">충중 학교통(通) 운영 및 피드백 가이드</h2>
                    </div>

                    <div class="space-y-3">
                        <div class="bg-indigo-50/70 border border-indigo-100 rounded-xl p-3.5 space-y-1">
                            <h3 class="font-bold text-slate-800 text-xs flex items-center gap-1.5">
                                <span class="w-4 h-4 rounded-full bg-indigo-600 text-white text-[10px] flex items-center justify-center">1</span>
                                담당자 전용 메뉴 및 피드백 권한
                            </h3>
                            <p class="text-[11px] text-slate-600 leading-relaxed">
                                일반 학생에게는 건의 작성 및 게시판만 보이며, 비밀번호(<code class="bg-white px-1 py-0.5 rounded border font-bold text-indigo-600">2027</code>)로 로그인한 담당자에게만 <strong>[분야별 통계]</strong>, <strong>[운영 가이드]</strong>, <strong>[피드백 작성]</strong>, <strong>[학생 개인 카톡 발송]</strong> 기능이 열립니다.
                            </p>
                        </div>

                        <div class="bg-emerald-50/70 border border-emerald-100 rounded-xl p-3.5 space-y-1">
                            <h3 class="font-bold text-slate-800 text-xs flex items-center gap-1.5">
                                <span class="w-4 h-4 rounded-full bg-emerald-600 text-white text-[10px] flex items-center justify-center">2</span>
                                실시간 클라우드 동기화
                            </h3>
                            <p class="text-[11px] text-slate-600 leading-relaxed">
                                학생이 본인 스마트폰에서 등록한 글은 클라우드 DB를 통해 담당자 기기에도 실시간으로 표시됩니다.
                            </p>
                        </div>

                        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 space-y-1.5">
                            <h4 class="font-bold text-slate-800 text-xs">📌 피드백 처리 순서</h4>
                            <ol class="text-[11px] text-slate-600 space-y-1 list-decimal list-inside leading-relaxed">
                                <li>상단 <strong>[담당자 로그인]</strong> 클릭 후 <code class="font-bold text-indigo-600">2027</code> 입력</li>
                                <li>건의 카드 하단의 <strong>[상태변경 · 피드백 작성]</strong> 터치</li>
                                <li>상태(<code class="font-semibold">검토중/완료/보류</code>) 선택 및 답변 입력</li>
                                <li><strong>[저장 후 개인 카톡 보내기]</strong>로 해당 학생에게 결과 발송</li>
                            </ol>
                        </div>
                    </div>
                </div>
            </div>
        </main>
    </div>

    <!-- ============================================== -->
    <!-- MODAL 1: 담당자 로그인 모달 -->
    <!-- ============================================== -->
    <div id="adminAuthModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-[360px] w-full p-5 shadow-xl space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-bold text-sm text-slate-900 flex items-center gap-1.5">
                    <i data-lucide="shield" class="w-4 h-4 text-indigo-600"></i>
                    담당자(선생님·학생회) 인증
                </h3>
                <button type="button" id="closeAdminAuthModalBtn" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">
                통계 조회, 피드백 작성 및 개인 카톡 발송을 사용하려면 담당자 비밀번호를 입력하세요.
            </p>
            <form id="adminAuthForm" class="space-y-3">
                <div>
                    <input type="password" inputmode="numeric" id="adminPinInput" placeholder="비밀번호 4자리" required class="w-full rounded-xl border border-slate-200 bg-slate-50 px-4 py-3 text-center text-lg tracking-widest font-bold text-slate-800 focus:bg-white focus:border-indigo-500 outline-none">
                </div>
                <p id="adminAuthError" class="hidden text-xs text-rose-600 font-semibold text-center">비밀번호가 일치하지 않습니다.</p>
                <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 rounded-xl text-xs transition cursor-pointer">
                    담당자 모드 열기
                </button>
            </form>
        </div>
    </div>

    <!-- ============================================== -->
    <!-- MODAL 2: 피드백 작성 및 상태 변경 모달 -->
    <!-- ============================================== -->
    <div id="feedbackModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-[420px] w-full p-5 shadow-xl space-y-4 max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between border-b border-slate-100 pb-2.5">
                <div>
                    <h3 class="font-bold text-base text-slate-900">건의 검토 및 피드백 작성</h3>
                    <p id="feedbackTargetInfo" class="text-[11px] text-slate-500 mt-0.5">대상: 2학년 3반 홍길동 학생</p>
                </div>
                <button type="button" id="closeFeedbackModalBtn" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- 원문 요약 -->
            <div class="bg-slate-50 rounded-xl p-3 border border-slate-200 text-xs space-y-1">
                <p id="feedbackOriginalTitle" class="font-bold text-slate-800"></p>
                <p id="feedbackOriginalContent" class="text-slate-600 line-clamp-3"></p>
            </div>

            <!-- 처리 상태 선택 -->
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-1.5">진행 상태 선택</label>
                <div class="grid grid-cols-4 gap-1.5">
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="접수대기" class="peer hidden">
                        <div class="text-center py-2 px-1 rounded-xl border border-slate-200 text-[11px] font-bold text-slate-600 peer-checked:bg-slate-800 peer-checked:text-white peer-checked:border-slate-800 transition">⚪ 대기</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="검토중" class="peer hidden">
                        <div class="text-center py-2 px-1 rounded-xl border border-slate-200 text-[11px] font-bold text-amber-700 peer-checked:bg-amber-500 peer-checked:text-white peer-checked:border-amber-500 transition">🟡 검토중</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="완료" class="peer hidden">
                        <div class="text-center py-2 px-1 rounded-xl border border-slate-200 text-[11px] font-bold text-emerald-700 peer-checked:bg-emerald-600 peer-checked:text-white peer-checked:border-emerald-600 transition">🟢 완료</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="보류" class="peer hidden">
                        <div class="text-center py-2 px-1 rounded-xl border border-slate-200 text-[11px] font-bold text-rose-700 peer-checked:bg-rose-600 peer-checked:text-white peer-checked:border-rose-600 transition">🔴 보류</div>
                    </label>
                </div>
            </div>

            <!-- 피드백 내용 입력 -->
            <div>
                <label for="feedbackText" class="block text-xs font-bold text-slate-700 mb-1">학생에게 전달할 피드백(답변) 내용</label>
                <textarea id="feedbackText" rows="3" placeholder="검토 결과, 반영 일정 또는 보류 사유를 작성해주세요." class="w-full rounded-xl border border-slate-200 bg-slate-50 p-3 text-xs text-slate-800 focus:bg-white focus:border-indigo-500 outline-none resize-none leading-relaxed"></textarea>
            </div>

            <!-- 저장 및 개인 카톡 전송 버튼 -->
            <div class="flex flex-col gap-2 pt-1">
                <button type="button" id="saveFeedbackOnlyBtn" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-4 rounded-xl text-xs transition cursor-pointer">
                    저장하기
                </button>
                <button type="button" id="saveAndKakaoFeedbackBtn" class="w-full bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] font-bold py-3 px-4 rounded-xl text-xs transition flex items-center justify-center gap-1.5 cursor-pointer">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                        <path d="M12 3C6.48 3 2 6.58 2 11c0 2.84 1.86 5.33 4.65 6.75-.16.59-.59 2.15-.67 2.49-.11.43.16.42.34.3.14-.09 2.19-1.48 3.08-2.09.84.13 1.71.2 2.6.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                    </svg>
                    <span>저장 후 개인 카톡 보내기</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ============================================== -->
    <!-- MODAL 3: 카카오톡 개인문자 전송 공용 모달 -->
    <!-- ============================================== -->
    <div id="kakaoShareModal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-[400px] w-full p-5 shadow-xl space-y-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-1.5 text-emerald-600">
                    <i data-lucide="check-circle-2" class="w-5 h-5"></i>
                    <h3 id="kakaoModalTitle" class="font-bold text-sm text-slate-900">카카오톡 전송 준비 완료</h3>
                </div>
                <button type="button" id="closeKakaoModalBtn" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <p id="kakaoModalSubtitle" class="text-xs text-slate-600 leading-relaxed">
                아래 피드백 메시지를 학생 카카오톡 개인 채팅방으로 전송합니다.
            </p>

            <!-- 카카오톡 말풍선 미리보기 -->
            <div class="bg-[#BACEE0] p-3.5 rounded-xl">
                <div class="bg-[#FEE500] text-[#191919] rounded-xl p-3 text-xs leading-relaxed shadow-xs whitespace-pre-wrap font-medium" id="messagePreview"></div>
            </div>

            <div class="space-y-2">
                <button type="button" id="openKakaoAppBtn" class="w-full bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] font-bold py-3 px-4 rounded-xl text-xs flex items-center justify-center gap-1.5 transition shadow-xs cursor-pointer">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                        <path d="M12 3C6.48 3 2 6.58 2 11c0 2.84 1.86 5.33 4.65 6.75-.16.59-.59 2.15-.67 2.49-.11.43.16.42.34.3.14-.09 2.19-1.48 3.08-2.09.84.13 1.71.2 2.6.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                    </svg>
                    카카오톡 앱 열어서 개인문자 보내기
                </button>
                <button type="button" id="copyMsgBtn" class="w-full bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold py-2.5 px-4 rounded-xl text-xs flex items-center justify-center gap-1.5 transition cursor-pointer">
                    <i data-lucide="copy" class="w-3.5 h-3.5"></i>
                    <span id="copyBtnText">전체 내용 복사하기</span>
                </button>
            </div>
        </div>
    </div>

    <!-- JavaScript 로직 (실시간 클라우드 DB 연동 포함) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, updateDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        if (window.lucide) {
            lucide.createIcons();
        }

        // 관리자 비밀번호 설정
        const ADMIN_PIN = "2027";
        let isAdminMode = false;

        // 실시간 데이터베이스 초기화
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'chungju-middle-school';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        let db = null;
        let auth = null;
        let currentUser = null;

        // 1. 대분류별 소분류 데이터 정의
        const categoryData = {
            "급식 및 매점": [
                "희망 메뉴 신청",
                "배식 시간 및 줄서기 동선 개선",
                "식당 위생 및 정수기 환경 개선",
                "매점 판매 품목 및 운영 건의",
                "기타"
            ],
            "시설 및 환경": [
                "냉난방기(에어컨·히터) 온도 및 고장",
                "화장실 위생 및 비품(휴지·비누) 보충",
                "책걸상·사물함·문고리 등 파손 수리",
                "교내 안전사고 위험 구역 개선",
                "기타"
            ],
            "수업 및 학습": [
                "도서관 희망 도서 및 이용 규칙",
                "수행평가 일정 및 시험 기간 자습 환경",
                "방과후학교 및 진로 체험 프로그램",
                "교실 학습 기자재(빔·태블릿·와이파이)",
                "기타"
            ],
            "교칙 및 학생생활": [
                "교복(생활복·체육복) 및 두발·용모 규정",
                "교내 스마트폰 및 전자기기 사용 규칙",
                "쉬는 시간·점심시간 휴게 공간 확충",
                "등하교 시간 및 교문 지도 건의",
                "기타"
            ],
            "학생자치 및 행사": [
                "체육대회·학교 축제 프로그램 제안",
                "신규 동아리 개설 및 활동 지원",
                "학생회 공약 이행 및 캠페인 아이디어",
                "점심시간 방송 및 이벤트 신청",
                "기타"
            ],
            "기타 및 칭찬해요": [
                "친구·선생님·교직원 칭찬해요 💖",
                "건의 플랫폼(웹/앱) 기능 개선 제안",
                "기타"
            ]
        };

        const categoryMeta = {
            "급식 및 매점": { icon: "🍱", color: "bg-orange-500", lightBg: "bg-orange-50", text: "text-orange-700" },
            "시설 및 환경": { icon: "🏫", color: "bg-blue-500", lightBg: "bg-blue-50", text: "text-blue-700" },
            "수업 및 학습": { icon: "📚", color: "bg-indigo-500", lightBg: "bg-indigo-50", text: "text-indigo-700" },
            "교칙 및 학생생활": { icon: "👔", color: "bg-purple-500", lightBg: "bg-purple-50", text: "text-purple-700" },
            "학생자치 및 행사": { icon: "🎉", color: "bg-pink-500", lightBg: "bg-pink-50", text: "text-pink-700" },
            "기타 및 칭찬해요": { icon: "💡", color: "bg-emerald-500", lightBg: "bg-emerald-50", text: "text-emerald-700" }
        };

        // 기본 예시 데이터
        const defaultSamples = [
            {
                id: "sample-1",
                grade: "2학년",
                classNum: "3반",
                studentName: "김민준",
                mainCategory: "급식 및 매점",
                subCategory: "희망 메뉴 신청",
                title: "수요일 특식으로 로제 떡볶이와 순대 튀김 건의합니다!",
                content: "요즘 날씨가 쌀쌀해져서 따뜻한 분식 메뉴가 나오면 학생들이 정말 좋아할 것 같습니다. 잔반도 줄일 수 있을 것 같아요.",
                status: "완료",
                feedback: "영양사 선생님과 협의하여 다음 달 둘째 주 수요일 중식 메뉴에 반영하기로 확정되었습니다! 좋은 의견 감사합니다.",
                createdAt: "2026.12.09",
                timestamp: 1796800000000
            },
            {
                id: "sample-2",
                grade: "3학년",
                classNum: "1반",
                studentName: "이서연",
                mainCategory: "시설 및 환경",
                subCategory: "화장실 위생 및 비품(휴지·비누) 보충",
                title: "본관 3층 여자화장실 손세정제 리필 요청",
                content: "점심시간 이후에 세면대 2곳의 손세정제가 비어있어서 손을 씻기 불편합니다. 수시로 확인해주시면 감사하겠습니다.",
                status: "검토중",
                feedback: "행정실 주무관님께 전달하여 즉시 리필 조치 중이며, 주간 점검표에 추가하도록 논의하고 있습니다.",
                createdAt: "2026.12.10",
                timestamp: 1796880000000
            }
        ];

        let suggestions = [...defaultSamples];
        let currentEditingId = null;
        let generatedMessageText = "";

        // DOM 요소 참조
        const mainCategorySelect = document.getElementById('mainCategory');
        const subCategorySelect = document.getElementById('subCategory');
        const contentTextarea = document.getElementById('content');
        const charCountSpan = document.getElementById('charCount');
        const suggestionForm = document.getElementById('suggestionForm');
        const suggestionListEl = document.getElementById('suggestionList');
        const totalBadgeCountEl = document.getElementById('totalBadgeCount');
        const filterCategorySelect = document.getElementById('filterCategory');
        const filterStatusSelect = document.getElementById('filterStatus');

        // 담당자 인증 관련 DOM
        const toggleAdminBtn = document.getElementById('toggleAdminBtn');
        const adminBadge = document.getElementById('adminBadge');
        const adminBtnText = document.getElementById('adminBtnText');
        const adminLockIcon = document.getElementById('adminLockIcon');
        const adminNavTabs = document.getElementById('adminNavTabs');
        const adminAuthModal = document.getElementById('adminAuthModal');
        const closeAdminAuthModalBtn = document.getElementById('closeAdminAuthModalBtn');
        const adminAuthForm = document.getElementById('adminAuthForm');
        const adminPinInput = document.getElementById('adminPinInput');
        const adminAuthError = document.getElementById('adminAuthError');
        const toastBanner = document.getElementById('toastBanner');
        const toastText = document.getElementById('toastText');

        function showToast(message) {
            toastText.textContent = message;
            toastBanner.classList.remove('hidden');
            toastBanner.classList.add('flex');
            setTimeout(() => {
                toastBanner.classList.add('hidden');
                toastBanner.classList.remove('flex');
            }, 3000);
        }

        // 피드백 모달 관련 DOM
        const feedbackModal = document.getElementById('feedbackModal');
        const closeFeedbackModalBtn = document.getElementById('closeFeedbackModalBtn');
        const feedbackTargetInfo = document.getElementById('feedbackTargetInfo');
        const feedbackOriginalTitle = document.getElementById('feedbackOriginalTitle');
        const feedbackOriginalContent = document.getElementById('feedbackOriginalContent');
        const feedbackText = document.getElementById('feedbackText');
        const saveFeedbackOnlyBtn = document.getElementById('saveFeedbackOnlyBtn');
        const saveAndKakaoFeedbackBtn = document.getElementById('saveAndKakaoFeedbackBtn');

        // 카톡 공유 모달 관련 DOM
        const kakaoShareModal = document.getElementById('kakaoShareModal');
        const closeKakaoModalBtn = document.getElementById('closeKakaoModalBtn');
        const kakaoModalTitle = document.getElementById('kakaoModalTitle');
        const kakaoModalSubtitle = document.getElementById('kakaoModalSubtitle');
        const messagePreview = document.getElementById('messagePreview');
        const openKakaoAppBtn = document.getElementById('openKakaoAppBtn');
        const copyMsgBtn = document.getElementById('copyMsgBtn');
        const copyBtnText = document.getElementById('copyBtnText');

        // ==========================================
        // 실시간 클라우드 데이터 동기화 초기화
        // ==========================================
        async function initRealtimeSync() {
            renderSuggestions();
            renderStatistics();

            if (!firebaseConfig) {
                const syncEl = document.getElementById('syncStatusText');
                if (syncEl) syncEl.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-amber-300"></span> 로컬 모드`;
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const cred = await signInWithCustomToken(auth, __initial_auth_token);
                    currentUser = cred.user;
                } else {
                    const cred = await signInAnonymously(auth);
                    currentUser = cred.user;
                }

                const suggestionsRef = collection(db, 'artifacts', appId, 'public', 'data', 'suggestions');
                onSnapshot(suggestionsRef, (snapshot) => {
                    const cloudItems = [];
                    snapshot.forEach((docSnap) => {
                        cloudItems.push({ id: docSnap.id, ...docSnap.data() });
                    });
                    cloudItems.sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0));
                    suggestions = [...cloudItems, ...defaultSamples];
                    renderSuggestions();
                    renderStatistics();
                }, (error) => {
                    console.error("실시간 동기화 오류:", error);
                });
            } catch (err) {
                console.error("클라우드 연결 실패:", err);
            }
        }

        // ==========================================
        // 대분류 선택 시 소분류 동적 생성 및 글자수 카운트
        // ==========================================
        mainCategorySelect.addEventListener('change', function() {
            const selectedMain = this.value;
            const subList = categoryData[selectedMain] || [];

            subCategorySelect.innerHTML = '<option value="" disabled selected>소분류를 선택하세요</option>';
            subList.forEach(sub => {
                const option = document.createElement('option');
                option.value = sub;
                option.textContent = sub;
                subCategorySelect.appendChild(option);
            });

            subCategorySelect.disabled = false;
            subCategorySelect.classList.remove('bg-slate-100', 'text-slate-500');
            subCategorySelect.classList.add('bg-slate-50', 'text-slate-800');
        });

        contentTextarea.addEventListener('input', function() {
            charCountSpan.textContent = `${this.value.length} / 500자`;
        });

        // ==========================================
        // 탭 전환 기능 (담당자 전용)
        // ==========================================
        const tabBtns = document.querySelectorAll('.tab-btn');
        const tabContents = {
            board: document.getElementById('tab-board'),
            stats: document.getElementById('tab-stats'),
            guide: document.getElementById('tab-guide')
        };

        function switchTab(targetTab) {
            tabBtns.forEach(b => {
                if (b.dataset.tab === targetTab) {
                    b.classList.remove('border-transparent', 'text-slate-500');
                    b.classList.add('border-indigo-600', 'text-indigo-600');
                } else {
                    b.classList.remove('border-indigo-600', 'text-indigo-600');
                    b.classList.add('border-transparent', 'text-slate-500');
                }
            });

            Object.keys(tabContents).forEach(key => {
                if (key === targetTab) {
                    tabContents[key].classList.remove('hidden');
                } else {
                    tabContents[key].classList.add('hidden');
                }
            });

            if (targetTab === 'stats') {
                renderStatistics();
            }
        }

        tabBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                if (!isAdminMode) return;
                switchTab(btn.dataset.tab);
            });
        });

        // ==========================================
        // 담당자(관리자) 모드 로그인 / 로그아웃
        // ==========================================
        function updateAdminUI() {
            if (isAdminMode) {
                adminBadge.classList.remove('hidden');
                adminBadge.classList.add('inline-flex');
                adminNavTabs.classList.remove('hidden');
                adminNavTabs.classList.add('flex');
                adminBtnText.textContent = "로그아웃";
                toggleAdminBtn.classList.remove('bg-slate-50', 'text-slate-700', 'border-slate-200');
                toggleAdminBtn.classList.add('bg-indigo-600', 'text-white', 'border-indigo-600');
                adminLockIcon.setAttribute('data-lucide', 'unlock');
                adminLockIcon.classList.remove('text-slate-500');
                adminLockIcon.classList.add('text-white');
            } else {
                adminBadge.classList.add('hidden');
                adminBadge.classList.remove('inline-flex');
                adminNavTabs.classList.add('hidden');
                adminNavTabs.classList.remove('flex');
                switchTab('board');
                adminBtnText.textContent = "담당자 로그인";
                toggleAdminBtn.classList.add('bg-slate-50', 'text-slate-700', 'border-slate-200');
                toggleAdminBtn.classList.remove('bg-indigo-600', 'text-white', 'border-indigo-600');
                adminLockIcon.setAttribute('data-lucide', 'lock');
                adminLockIcon.classList.add('text-slate-500');
                adminLockIcon.classList.remove('text-white');
            }
            if (window.lucide) lucide.createIcons();
            renderSuggestions();
        }

        toggleAdminBtn.addEventListener('click', () => {
            if (isAdminMode) {
                isAdminMode = false;
                updateAdminUI();
            } else {
                adminPinInput.value = "";
                adminAuthError.classList.add('hidden');
                adminAuthModal.classList.remove('hidden');
                adminAuthModal.classList.add('flex');
                setTimeout(() => adminPinInput.focus(), 100);
            }
        });

        closeAdminAuthModalBtn.addEventListener('click', () => {
            adminAuthModal.classList.add('hidden');
            adminAuthModal.classList.remove('flex');
        });

        adminAuthForm.addEventListener('submit', (e) => {
            e.preventDefault();
            if (adminPinInput.value.trim() === ADMIN_PIN) {
                isAdminMode = true;
                adminAuthModal.classList.add('hidden');
                adminAuthModal.classList.remove('flex');
                updateAdminUI();
            } else {
                adminAuthError.classList.remove('hidden');
                adminPinInput.value = "";
                adminPinInput.focus();
            }
        });

        // ==========================================
        // 건의사항 제출 -> 클라우드 DB 저장 (게시판 등록)
        // ==========================================
        suggestionForm.addEventListener('submit', async function(e) {
            e.preventDefault();

            const grade = document.getElementById('grade').value;
            const classNum = document.getElementById('classNum').value;
            const studentName = document.getElementById('studentName').value.trim();
            const mainCat = mainCategorySelect.value;
            const subCat = subCategorySelect.value;
            const title = document.getElementById('title').value.trim();
            const content = contentTextarea.value.trim();

            const today = new Date();
            const dateStr = `${today.getFullYear()}.${String(today.getMonth() + 1).padStart(2, '0')}.${String(today.getDate()).padStart(2, '0')}`;

            const newSuggestionData = {
                grade,
                classNum,
                studentName,
                mainCategory: mainCat,
                subCategory: subCat,
                title,
                content,
                status: "접수대기",
                feedback: "",
                createdAt: dateStr,
                timestamp: Date.now()
            };

            if (db && currentUser) {
                try {
                    const suggestionsRef = collection(db, 'artifacts', appId, 'public', 'data', 'suggestions');
                    await addDoc(suggestionsRef, newSuggestionData);
                } catch (err) {
                    console.error("건의 등록 저장 실패:", err);
                }
            } else {
                suggestions.unshift({ id: String(Date.now()), ...newSuggestionData });
                renderSuggestions();
                renderStatistics();
            }

            suggestionForm.reset();
            subCategorySelect.innerHTML = '<option value="" disabled selected>대분류를 먼저 선택해주세요</option>';
            subCategorySelect.disabled = true;
            subCategorySelect.classList.add('bg-slate-100', 'text-slate-500');
            charCountSpan.textContent = '0 / 500자';

            showToast("✅ 건의사항이 게시판에 성공적으로 등록되었습니다!");
            suggestionListEl.scrollIntoView({ behavior: 'smooth', block: 'start' });
        });

        // ==========================================
        // 게시판 렌더링 함수
        // ==========================================
        function getStatusBadgeHTML(status) {
            switch (status) {
                case "검토중":
                    return `<span class="inline-flex items-center gap-1 bg-amber-100 text-amber-800 text-[11px] font-bold px-2 py-0.5 rounded-full">🟡 검토중</span>`;
                case "완료":
                    return `<span class="inline-flex items-center gap-1 bg-emerald-100 text-emerald-800 text-[11px] font-bold px-2 py-0.5 rounded-full">🟢 완료</span>`;
                case "보류":
                    return `<span class="inline-flex items-center gap-1 bg-rose-100 text-rose-800 text-[11px] font-bold px-2 py-0.5 rounded-full">🔴 보류</span>`;
                default:
                    return `<span class="inline-flex items-center gap-1 bg-slate-100 text-slate-700 text-[11px] font-bold px-2 py-0.5 rounded-full">⚪ 접수대기</span>`;
            }
        }

        function escapeHTML(str) {
            if (!str) return "";
            return str.replace(/[&<>"']/g, function(m) {
                return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#039;' }[m];
            });
        }

        function renderSuggestions() {
            const selectedCat = filterCategorySelect.value;
            const selectedStat = filterStatusSelect.value;

            const filtered = suggestions.filter(item => {
                const matchCat = (selectedCat === "ALL" || item.mainCategory === selectedCat);
                const matchStat = (selectedStat === "ALL" || item.status === selectedStat);
                return matchCat && matchStat;
            });

            totalBadgeCountEl.textContent = `${filtered.length}건`;

            if (filtered.length === 0) {
                suggestionListEl.innerHTML = `
                    <div class="bg-white rounded-2xl border border-slate-200 p-8 text-center text-slate-400">
                        <p class="text-xs font-semibold">조건에 해당하는 건의사항이 없습니다.</p>
                    </div>
                `;
                return;
            }

            suggestionListEl.innerHTML = filtered.map(item => {
                const meta = categoryMeta[item.mainCategory] || { icon: "📌", lightBg: "bg-slate-100", text: "text-slate-700" };
                const hasFeedback = item.feedback && item.feedback.trim().length > 0;

                return `
                    <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs space-y-3">
                        <div class="flex items-start justify-between gap-2">
                            <div class="flex flex-wrap items-center gap-1">
                                <span class="inline-flex items-center gap-1 ${meta.lightBg} ${meta.text} text-[11px] font-bold px-2 py-0.5 rounded-md">
                                    ${meta.icon} ${escapeHTML(item.mainCategory)}
                                </span>
                                <span class="text-[11px] font-medium text-slate-500 bg-slate-100 px-2 py-0.5 rounded-md">
                                    ${escapeHTML(item.subCategory)}
                                </span>
                            </div>
                            <div class="shrink-0">
                                ${getStatusBadgeHTML(item.status)}
                            </div>
                        </div>

                        <div>
                            <h4 class="font-bold text-slate-900 text-sm mb-1 leading-snug">${escapeHTML(item.title)}</h4>
                            <p class="text-xs text-slate-600 leading-relaxed whitespace-pre-line">${escapeHTML(item.content)}</p>
                        </div>

                        ${hasFeedback ? `
                            <div class="bg-indigo-50/70 border border-indigo-100 rounded-xl p-3 space-y-1.5">
                                <div class="flex items-center justify-between gap-1">
                                    <span class="text-[11px] font-bold text-indigo-700 flex items-center gap-1">
                                        <i data-lucide="corner-down-right" class="w-3 h-3"></i>
                                        학교 피드백 (${item.status})
                                    </span>
                                    ${isAdminMode ? `
                                        <button type="button" onclick="sendFeedbackKakao('${item.id}')" class="inline-flex items-center gap-1 bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] text-[10px] font-bold px-2 py-1 rounded-lg shadow-xs transition cursor-pointer">
                                            <i data-lucide="send" class="w-3 h-3"></i>
                                            개인 카톡 발송
                                        </button>
                                    ` : ''}
                                </div>
                                <p class="text-xs text-slate-700 leading-relaxed pl-4">${escapeHTML(item.feedback)}</p>
                            </div>
                        ` : ''}

                        <div class="pt-2 border-t border-slate-100 flex items-center justify-between gap-2 text-[11px] text-slate-500">
                            <div class="flex items-center gap-1.5">
                                <span class="font-semibold text-slate-700">
                                    ${isAdminMode 
                                        ? `${escapeHTML(item.grade)} ${escapeHTML(item.classNum)} ${escapeHTML(item.studentName)}` 
                                        : '익명 학생'}
                                </span>
                                <span>•</span>
                                <span>${item.createdAt}</span>
                            </div>

                            ${isAdminMode ? `
                                <button type="button" onclick="openFeedbackModal('${item.id}')" class="inline-flex items-center gap-1 text-indigo-600 bg-indigo-50 active:bg-indigo-100 font-bold px-2.5 py-1.5 rounded-lg transition cursor-pointer">
                                    <i data-lucide="message-square-plus" class="w-3 h-3"></i>
                                    피드백 작성
                                </button>
                            ` : ''}
                        </div>
                    </div>
                `;
            }).join('');

            if (window.lucide) lucide.createIcons();
        }

        filterCategorySelect.addEventListener('change', renderSuggestions);
        filterStatusSelect.addEventListener('change', renderSuggestions);

        // ==========================================
        // 피드백 작성 모달 및 개인 카카오톡 발송
        // ==========================================
        window.openFeedbackModal = function(id) {
            if (!isAdminMode) return;
            const target = suggestions.find(s => String(s.id) === String(id));
            if (!target) return;

            currentEditingId = String(id);
            feedbackTargetInfo.textContent = `대상: ${target.grade} ${target.classNum} ${target.studentName} 학생`;
            feedbackOriginalTitle.textContent = `[${target.mainCategory} > ${target.subCategory}] ${target.title}`;
            feedbackOriginalContent.textContent = target.content;
            feedbackText.value = target.feedback || "";

            const radios = document.querySelectorAll('input[name="feedbackStatus"]');
            radios.forEach(r => {
                r.checked = (r.value === target.status);
            });

            feedbackModal.classList.remove('hidden');
            feedbackModal.classList.add('flex');
        };

        closeFeedbackModalBtn.addEventListener('click', () => {
            feedbackModal.classList.add('hidden');
            feedbackModal.classList.remove('flex');
        });

        async function saveFeedbackData() {
            if (!currentEditingId) return null;
            const target = suggestions.find(s => String(s.id) === String(currentEditingId));
            if (!target) return null;

            const selectedRadio = document.querySelector('input[name="feedbackStatus"]:checked');
            const newStatus = selectedRadio ? selectedRadio.value : target.status;
            const newFeedback = feedbackText.value.trim();

            target.status = newStatus;
            target.feedback = newFeedback;

            if (db && currentUser && !String(currentEditingId).startsWith('sample-')) {
                try {
                    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'suggestions', String(currentEditingId));
                    await updateDoc(docRef, {
                        status: newStatus,
                        feedback: newFeedback
                    });
                } catch (err) {
                    console.error("피드백 업데이트 오류:", err);
                }
            } else {
                renderSuggestions();
                renderStatistics();
            }

            feedbackModal.classList.add('hidden');
            feedbackModal.classList.remove('flex');
            return target;
        }

        saveFeedbackOnlyBtn.addEventListener('click', async () => {
            await saveFeedbackData();
        });

        saveAndKakaoFeedbackBtn.addEventListener('click', async () => {
            const updatedItem = await saveFeedbackData();
            if (updatedItem) {
                sendFeedbackKakao(updatedItem.id);
            }
        });

        window.sendFeedbackKakao = function(id) {
            const item = suggestions.find(s => String(s.id) === String(id));
            if (!item) return;

            const statusEmoji = {
                "접수대기": "⚪",
                "검토중": "🟡",
                "완료": "🟢",
                "보류": "🔴"
            }[item.status] || "📌";

            const feedbackContent = item.feedback ? item.feedback : "현재 담당 부서에서 내용을 확인하고 있습니다.";

            const msg = `[🏫 충중 학교통(通) 피드백 알림]\n\n` +
                        `👋 ${item.grade} ${item.classNum} ${item.studentName} 학생, 안녕하세요!\n` +
                        `건의해주신 내용에 대한 처리 결과를 안내해 드립니다.\n\n` +
                        `📌 건의 제목: ${item.title}\n` +
                        `📊 처리 상태: ${statusEmoji} [${item.status}]\n\n` +
                        `💬 학교(학생회) 답변:\n${feedbackContent}`;

            openKakaoShareModal(
                `${item.studentName} 학생에게 피드백 카톡 보내기`,
                "아래 피드백 내용을 학생 개인 카카오톡으로 전송합니다.",
                msg
            );
        };

        // ==========================================
        // 카카오톡 전송 모달 제어 및 클립보드 복사
        // ==========================================
        function openKakaoShareModal(title, subtitle, text) {
            kakaoModalTitle.textContent = title;
            kakaoModalSubtitle.textContent = subtitle;
            generatedMessageText = text;
            messagePreview.textContent = text;
            copyBtnText.textContent = "전체 내용 복사하기";
            kakaoShareModal.classList.remove('hidden');
            kakaoShareModal.classList.add('flex');
        }

        closeKakaoModalBtn.addEventListener('click', () => {
            kakaoShareModal.classList.add('hidden');
            kakaoShareModal.classList.remove('flex');
        });

        function copyToClipboard(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
            } catch (err) {
                console.error('클립보드 복사 실패:', err);
            }
            document.body.removeChild(textarea);
        }

        copyMsgBtn.addEventListener('click', () => {
            copyToClipboard(generatedMessageText);
            copyBtnText.textContent = "✅ 복사 완료! 카톡 대화창에 붙여넣으세요";
            setTimeout(() => {
                copyBtnText.textContent = "전체 내용 복사하기";
            }, 3000);
        });

        openKakaoAppBtn.addEventListener('click', () => {
            copyToClipboard(generatedMessageText);
            const encodedMsg = encodeURIComponent(generatedMessageText);
            window.location.href = `kakaotalk://msg/text/${encodedMsg}`;
        });

        // ==========================================
        // 분야별 통계 대시보드 렌더링
        // ==========================================
        function renderStatistics() {
            const total = suggestions.length;
            const reviewing = suggestions.filter(s => s.status === "검토중").length;
            const completed = suggestions.filter(s => s.status === "완료").length;
            const pendingOrHold = suggestions.filter(s => s.status === "접수대기" || s.status === "보류").length;

            document.getElementById('statTotal').textContent = `${total}건`;
            document.getElementById('statReviewing').textContent = `${reviewing}건`;
            document.getElementById('statCompleted').textContent = `${completed}건`;
            document.getElementById('statPendingOrHold').textContent = `${pendingOrHold}건`;

            const chartContainer = document.getElementById('categoryStatsChart');
            const categories = Object.keys(categoryData);

            chartContainer.innerHTML = categories.map(cat => {
                const count = suggestions.filter(s => s.mainCategory === cat).length;
                const percent = total > 0 ? Math.round((count / total) * 100) : 0;
                const meta = categoryMeta[cat];

                return `
                    <div class="space-y-1">
                        <div class="flex items-center justify-between text-xs font-bold">
                            <span class="text-slate-700">${meta.icon} ${cat}</span>
                            <span class="text-slate-900">${count}건 <span class="text-slate-400 font-normal">(${percent}%)</span></span>
                        </div>
                        <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden">
                            <div class="h-full ${meta.color} rounded-full progress-bar" style="width: ${percent}%"></div>
                        </div>
                    </div>
                `;
            }).join('');

            const gradeContainer = document.getElementById('gradeStatsContainer');
            const grades = ["1학년", "2학년", "3학년"];
            gradeContainer.innerHTML = grades.map(g => {
                const count = suggestions.filter(s => s.grade === g).length;
                const percent = total > 0 ? Math.round((count / total) * 100) : 0;
                return `
                    <div class="bg-slate-50 rounded-xl p-3 border border-slate-100 text-center">
                        <p class="text-[11px] font-semibold text-slate-500">${g}</p>
                        <p class="text-base font-extrabold text-slate-800 mt-0.5">${count}건</p>
                        <span class="inline-block mt-1 text-[10px] font-bold text-indigo-600 bg-indigo-100/70 px-2 py-0.5 rounded-md">${percent}%</span>
                    </div>
                `;
            }).join('');
        }

        // 초기 실행
        initRealtimeSync();
    </script>
</body>
</html> 
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>충중 학교통(通) - 중학교 건의 및 피드백 플랫폼</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts (Pretendard / Inter / Noto Sans KR) -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Noto Sans KR', sans-serif;
            background-color: #f8fafc;
        }
        .fade-in {
            animation: fadeIn 0.25s ease-out forwards;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .progress-bar {
            transition: width 0.6s cubic-bezier(0.22, 1, 0.36, 1);
        }
    </style>
</head>
<body class="text-slate-800 antialiased min-h-screen flex flex-col">

    <!-- 상단 네비게이션 -->
    <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-xs">
        <div class="max-w-4xl mx-auto px-4 py-3.5 flex items-center justify-between gap-2">
            <div class="flex items-center gap-2.5">
                <div class="bg-indigo-600 text-white p-2 rounded-xl shadow-sm">
                    <i data-lucide="school" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="font-extrabold text-lg sm:text-xl tracking-tight text-slate-900">충중 학교통(通)</h1>
                    <p class="text-[11px] sm:text-xs text-slate-500">학생과 학교가 하나로 통하는 소통 창구</p>
                </div>
            </div>

            <!-- 담당자(관리자) 모드 전환 버튼 -->
            <div class="flex items-center gap-2">
                <span id="adminBadge" class="hidden sm:inline-flex items-center gap-1 bg-indigo-100 text-indigo-700 text-xs font-bold px-2.5 py-1 rounded-full">
                    <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                    담당자 모드 ON
                </span>
                <button id="toggleAdminBtn" type="button" class="inline-flex items-center gap-1.5 text-xs font-bold px-3 py-2 rounded-xl border border-slate-200 bg-slate-50 hover:bg-slate-100 text-slate-700 transition cursor-pointer">
                    <i data-lucide="lock" id="adminLockIcon" class="w-3.5 h-3.5 text-slate-500"></i>
                    <span id="adminBtnText">담당자 로그인</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 메인 탭 내비게이션 -->
    <div class="bg-white border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 flex gap-2 sm:gap-6 overflow-x-auto">
            <button type="button" data-tab="board" class="tab-btn py-3.5 px-2 text-sm font-bold border-b-2 border-indigo-600 text-indigo-600 flex items-center gap-2 cursor-pointer whitespace-nowrap">
                <i data-lucide="message-square" class="w-4 h-4"></i>
                건의하기 & 현황판
            </button>
            <button type="button" data-tab="stats" class="tab-btn py-3.5 px-2 text-sm font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 flex items-center gap-2 cursor-pointer whitespace-nowrap">
                <i data-lucide="bar-chart-3" class="w-4 h-4"></i>
                분야별 건의 통계
            </button>
            <button type="button" data-tab="guide" class="tab-btn py-3.5 px-2 text-sm font-bold border-b-2 border-transparent text-slate-500 hover:text-slate-800 flex items-center gap-2 cursor-pointer whitespace-nowrap">
                <i data-lucide="info" class="w-4 h-4"></i>
                운영 · 인계 가이드
            </button>
        </div>
    </div>

    <!-- 메인 컨텐츠 컨테이너 -->
    <main class="flex-1 max-w-4xl w-full mx-auto px-4 py-6 sm:py-8">

        <!-- ============================================== -->
        <!-- TAB 1: 건의하기 & 실시간 현황판 -->
        <!-- ============================================== -->
        <div id="tab-board" class="space-y-8 fade-in">
            
            <!-- 상단 안내 배너 -->
            <div class="bg-gradient-to-r from-indigo-600 to-blue-600 rounded-2xl p-5 sm:p-6 text-white shadow-md">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div>
                        <span class="inline-block bg-white/20 text-white text-xs font-semibold px-2.5 py-1 rounded-full mb-2">충주중학교 학생자치 소통 플랫폼</span>
                        <h2 class="text-xl sm:text-2xl font-bold mb-1">충중 학교통(通), 여러분의 생각을 들려주세요!</h2>
                        <p class="text-indigo-100 text-xs sm:text-sm leading-relaxed">
                            작성한 건의사항은 실시간 현황판에 등록되며, 담당 선생님과 학생회의 검토 후 피드백을 받아보실 수 있습니다.
                        </p>
                    </div>
                    <div class="bg-white/10 backdrop-blur-xs rounded-xl p-3 text-center shrink-0 border border-white/15">
                        <p class="text-[11px] text-indigo-100">실시간 연동 상태</p>
                        <p id="syncStatusText" class="text-xs font-bold text-emerald-300 flex items-center justify-center gap-1 mt-0.5">
                            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                            클라우드 동기화 중
                        </p>
                    </div>
                </div>
            </div>

            <!-- 1. 건의사항 입력 폼 카드 -->
            <section class="bg-white rounded-2xl shadow-sm border border-slate-200 p-5 sm:p-7">
                <div class="flex items-center gap-2 pb-3 mb-5 border-b border-slate-100">
                    <span class="bg-indigo-100 text-indigo-700 text-xs font-bold px-2.5 py-1 rounded-lg">새 글 작성</span>
                    <h3 class="font-bold text-slate-800 text-base">건의사항 작성하기</h3>
                </div>

                <form id="suggestionForm" class="space-y-5">
                    <!-- 작성자 정보 -->
                    <div>
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-5 h-5 rounded-full bg-indigo-600 text-white text-[11px] font-bold flex items-center justify-center">1</span>
                            <h4 class="font-semibold text-sm text-slate-700">작성자 정보</h4>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-3 gap-3.5">
                            <div>
                                <label for="grade" class="block text-xs font-semibold text-slate-600 mb-1">학년 <span class="text-rose-500">*</span></label>
                                <select id="grade" required class="w-full rounded-xl border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-medium text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none">
                                    <option value="" disabled selected>학년 선택</option>
                                    <option value="1학년">1학년</option>
                                    <option value="2학년">2학년</option>
                                    <option value="3학년">3학년</option>
                                </select>
                            </div>
                            <div>
                                <label for="classNum" class="block text-xs font-semibold text-slate-600 mb-1">반 (1~6반) <span class="text-rose-500">*</span></label>
                                <select id="classNum" required class="w-full rounded-xl border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-medium text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none">
                                    <option value="" disabled selected>반 선택</option>
                                    <option value="1반">1반</option>
                                    <option value="2반">2반</option>
                                    <option value="3반">3반</option>
                                    <option value="4반">4반</option>
                                    <option value="5반">5반</option>
                                    <option value="6반">6반</option>
                                </select>
                            </div>
                            <div>
                                <label for="studentName" class="block text-xs font-semibold text-slate-600 mb-1">이름 <span class="text-rose-500">*</span></label>
                                <input type="text" id="studentName" placeholder="예: 홍길동" required maxlength="10" class="w-full rounded-xl border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-medium text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none">
                            </div>
                        </div>
                    </div>

                    <!-- 건의 분야 선택 -->
                    <div>
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-5 h-5 rounded-full bg-indigo-600 text-white text-[11px] font-bold flex items-center justify-center">2</span>
                            <h4 class="font-semibold text-sm text-slate-700">건의 분야 선택</h4>
                        </div>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                            <div>
                                <label for="mainCategory" class="block text-xs font-semibold text-slate-600 mb-1">대분류 <span class="text-rose-500">*</span></label>
                                <select id="mainCategory" required class="w-full rounded-xl border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-medium text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none">
                                    <option value="" disabled selected>대분류를 선택하세요</option>
                                    <option value="급식 및 매점">🍱 급식 및 매점</option>
                                    <option value="시설 및 환경">🏫 시설 및 환경</option>
                                    <option value="수업 및 학습">📚 수업 및 학습</option>
                                    <option value="교칙 및 학생생활">👔 교칙 및 학생생활</option>
                                    <option value="학생자치 및 행사">🎉 학생자치 및 행사</option>
                                    <option value="기타 및 칭찬해요">💡 기타 및 칭찬해요</option>
                                </select>
                            </div>
                            <div>
                                <label for="subCategory" class="block text-xs font-semibold text-slate-600 mb-1">소분류 <span class="text-rose-500">*</span></label>
                                <select id="subCategory" required disabled class="w-full rounded-xl border-slate-200 bg-slate-100 px-3.5 py-2.5 text-sm font-medium text-slate-500 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none disabled:cursor-not-allowed">
                                    <option value="" disabled selected>대분류를 먼저 선택해주세요</option>
                                </select>
                            </div>
                        </div>
                    </div>

                    <!-- 건의 상세 내용 -->
                    <div>
                        <div class="flex items-center gap-2 mb-3">
                            <span class="w-5 h-5 rounded-full bg-indigo-600 text-white text-[11px] font-bold flex items-center justify-center">3</span>
                            <h4 class="font-semibold text-sm text-slate-700">건의 내용 작성</h4>
                        </div>
                        <div class="space-y-3">
                            <div>
                                <label for="title" class="block text-xs font-semibold text-slate-600 mb-1">건의 제목 <span class="text-rose-500">*</span></label>
                                <input type="text" id="title" placeholder="건의할 핵심 내용을 한 줄로 적어주세요" required maxlength="60" class="w-full rounded-xl border-slate-200 bg-slate-50 px-3.5 py-2.5 text-sm font-medium text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none">
                            </div>
                            <div>
                                <div class="flex justify-between items-center mb-1">
                                    <label for="content" class="block text-xs font-semibold text-slate-600">상세 내용 <span class="text-rose-500">*</span></label>
                                    <span id="charCount" class="text-xs text-slate-400">0 / 500자</span>
                                </div>
                                <textarea id="content" rows="3" maxlength="500" required placeholder="구체적인 상황이나 바라는 점을 자세히 적어주세요." class="w-full rounded-xl border-slate-200 bg-slate-50 p-3.5 text-sm text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 transition outline-none resize-none"></textarea>
                            </div>
                        </div>
                    </div>

                    <!-- 제출 버튼 -->
                    <div class="pt-1">
                        <button type="submit" class="w-full bg-[#FEE500] hover:bg-[#F4DC00] active:scale-[0.99] text-[#191919] font-bold py-3.5 px-6 rounded-xl shadow-sm transition flex items-center justify-center gap-2.5 text-sm sm:text-base cursor-pointer">
                            <svg class="w-5 h-5 fill-current" viewBox="0 0 24 24">
                                <path d="M12 3C6.48 3 2 6.58 2 11c0 2.84 1.86 5.33 4.65 6.75-.16.59-.59 2.15-.67 2.49-.11.43.16.42.34.3.14-.09 2.19-1.48 3.08-2.09.84.13 1.71.2 2.6.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                            </svg>
                            <span>제출하기 (게시판 등록 및 담당자 카톡 전송)</span>
                        </button>
                    </div>
                </form>
            </section>

            <!-- 2. 실시간 건의 현황 및 피드백 게시판 -->
            <section class="space-y-4">
                <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div>
                        <h3 class="text-lg font-bold text-slate-900 flex items-center gap-2">
                            <i data-lucide="list-checks" class="w-5 h-5 text-indigo-600"></i>
                            실시간 건의 현황 및 학교 피드백
                            <span id="totalBadgeCount" class="bg-indigo-100 text-indigo-700 text-xs font-bold px-2.5 py-0.5 rounded-full">0건</span>
                        </h3>
                        <p class="text-xs text-slate-500 mt-0.5">학생들이 제출한 건의사항과 담당자(학생회·선생님)의 답변 내역입니다.</p>
                    </div>

                    <!-- 필터 컨트롤 -->
                    <div class="flex flex-wrap items-center gap-2">
                        <select id="filterCategory" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs font-semibold text-slate-700 outline-none focus:border-indigo-500">
                            <option value="ALL">전체 대분류</option>
                            <option value="급식 및 매점">🍱 급식 및 매점</option>
                            <option value="시설 및 환경">🏫 시설 및 환경</option>
                            <option value="수업 및 학습">📚 수업 및 학습</option>
                            <option value="교칙 및 학생생활">👔 교칙 및 학생생활</option>
                            <option value="학생자치 및 행사">🎉 학생자치 및 행사</option>
                            <option value="기타 및 칭찬해요">💡 기타 및 칭찬해요</option>
                        </select>
                        <select id="filterStatus" class="rounded-xl border border-slate-200 bg-white px-3 py-2 text-xs font-semibold text-slate-700 outline-none focus:border-indigo-500">
                            <option value="ALL">전체 상태</option>
                            <option value="접수대기">⚪ 접수대기</option>
                            <option value="검토중">🟡 검토중</option>
                            <option value="완료">🟢 완료</option>
                            <option value="보류">🔴 보류</option>
                        </select>
                    </div>
                </div>

                <!-- 건의 카드 리스트 영역 -->
                <div id="suggestionList" class="space-y-4">
                    <!-- JS로 동적 렌더링 -->
                </div>
            </section>
        </div>

        <!-- ============================================== -->
        <!-- TAB 2: 분야별 건의 통계 대시보드 -->
        <!-- ============================================== -->
        <div id="tab-stats" class="hidden space-y-6 fade-in">
            <!-- 요약 카드 4개 -->
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3.5">
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs">
                    <p class="text-xs font-semibold text-slate-500">총 접수 건의</p>
                    <p id="statTotal" class="text-2xl font-extrabold text-slate-900 mt-1">0건</p>
                </div>
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs">
                    <p class="text-xs font-semibold text-amber-600">🟡 검토중</p>
                    <p id="statReviewing" class="text-2xl font-extrabold text-amber-600 mt-1">0건</p>
                </div>
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs">
                    <p class="text-xs font-semibold text-emerald-600">🟢 처리 완료</p>
                    <p id="statCompleted" class="text-2xl font-extrabold text-emerald-600 mt-1">0건</p>
                </div>
                <div class="bg-white rounded-2xl border border-slate-200 p-4 shadow-xs">
                    <p class="text-xs font-semibold text-rose-600">🔴 보류 / 대기</p>
                    <p id="statPendingOrHold" class="text-2xl font-extrabold text-slate-700 mt-1">0건</p>
                </div>
            </div>

            <!-- 대분류별 건의 분포 시각화 차트 -->
            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
                <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                    <div>
                        <h3 class="font-bold text-slate-900 text-base">대분류별 건의 접수 현황</h3>
                        <p class="text-xs text-slate-500 mt-0.5">어떤 분야에 학생들의 의견이 가장 많이 모였는지 한눈에 확인하세요.</p>
                    </div>
                    <span class="text-xs font-semibold text-indigo-600 bg-indigo-50 px-3 py-1 rounded-full">실시간 집계</span>
                </div>

                <div id="categoryStatsChart" class="space-y-4">
                    <!-- JS로 그래프 렌더링 -->
                </div>
            </div>

            <!-- 학년별 참여 통계 -->
            <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-4">
                <h3 class="font-bold text-slate-900 text-base">학년별 참여 현황</h3>
                <div id="gradeStatsContainer" class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <!-- JS로 렌더링 -->
                </div>
            </div>
        </div>

        <!-- ============================================== -->
        <!-- TAB 3: 운영 · 인계 가이드 -->
        <!-- ============================================== -->
        <div id="tab-guide" class="hidden space-y-6 fade-in">
            <div class="bg-white rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-xs space-y-6">
                <div class="border-b border-slate-100 pb-4">
                    <span class="bg-indigo-100 text-indigo-700 text-xs font-bold px-2.5 py-1 rounded-lg">실제 학교 운영 매뉴얼</span>
                    <h2 class="text-xl font-extrabold text-slate-900 mt-2">제작자와 피드백 담당자(선생님·학생회) 분리 운영 방법</h2>
                    <p class="text-xs sm:text-sm text-slate-600 mt-1">
                        앱을 만든 사람과 실제로 학생들의 건의를 검토하고 답변하는 사람이 다를 때 아래 방식으로 운영합니다.
                    </p>
                </div>

                <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                    <!-- 1. 권한 분리 -->
                    <div class="bg-indigo-50/60 border border-indigo-100 rounded-2xl p-5 space-y-2.5">
                        <div class="w-9 h-9 rounded-xl bg-indigo-600 text-white flex items-center justify-center font-bold">1</div>
                        <h3 class="font-bold text-slate-800 text-sm">담당자 전용 비밀번호(PIN) 분리</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            학생들에게는 일반 화면만 보이고, 상단 <strong>[담당자 로그인]</strong> 버튼에 담당자 비밀번호(<code class="bg-white px-1.5 py-0.5 rounded border font-bold text-indigo-600">2027</code>)를 입력한 담당 선생님·학생회 임원에게만 <strong>[피드백 작성]</strong>과 <strong>[개인 카톡 발송]</strong> 버튼이 열립니다.
                        </p>
                    </div>

                    <!-- 2. 클라우드 DB 연동 -->
                    <div class="bg-emerald-50/60 border border-emerald-100 rounded-2xl p-5 space-y-2.5">
                        <div class="w-9 h-9 rounded-xl bg-emerald-600 text-white flex items-center justify-center font-bold">2</div>
                        <h3 class="font-bold text-slate-800 text-sm">서로 다른 폰/PC에서 실시간 데이터 공유</h3>
                        <p class="text-xs text-slate-600 leading-relaxed">
                            실시간 클라우드 저장소가 연결되어 학생이 본인 스마트폰으로 올린 글을 담당자 PC에서 즉시 확인하고 답변할 수 있습니다. 담당자가 상태를 변경하면 학생 화면에도 실시간으로 반영됩니다.
                        </p>
                    </div>
                </div>

                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-5 space-y-3">
                    <h4 class="font-bold text-slate-800 text-sm flex items-center gap-2">
                        <i data-lucide="share-2" class="w-4 h-4 text-indigo-600"></i>
                        학교 내 배포 및 담당자 인계 절차
                    </h4>
                    <ol class="text-xs text-slate-600 space-y-2 list-decimal list-inside leading-relaxed">
                        <li><strong>학생 배포용 QR코드 생성:</strong> 이 웹앱의 주소(URL)를 QR코드로 만들어 각 반 게시판이나 학교 홈페이지에 게시합니다.</li>
                        <li><strong>담당자 전달:</strong> 학생회장 및 담당 선생님께는 동일한 주소와 함께 <strong>담당자 비밀번호(<code class="font-bold text-indigo-600">2027</code>)</strong>만 전달합니다.</li>
                        <li><strong>피드백 처리 흐름:</strong> 학생 건의 등록 → 담당자 로그인(`2027`) → 상태 변경(`검토중`/`완료`/`보류`) 및 답변 입력 → <strong>[학생 개인 카톡 발송]</strong> 클릭으로 해당 학생에게 결과 전송!</li>
                    </ol>
                </div>
            </div>
        </div>
    </main>

    <!-- ============================================== -->
    <!-- MODAL 1: 담당자 로그인 모달 -->
    <!-- ============================================== -->
    <div id="adminAuthModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-xl space-y-4">
            <div class="flex items-center justify-between">
                <h3 class="font-bold text-base text-slate-900 flex items-center gap-2">
                    <i data-lucide="shield" class="w-5 h-5 text-indigo-600"></i>
                    담당자(선생님·학생회) 인증
                </h3>
                <button type="button" id="closeAdminAuthModalBtn" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <p class="text-xs text-slate-500 leading-relaxed">
                피드백 작성 및 학생 개인 카톡 전송 기능을 사용하려면 담당자 비밀번호를 입력하세요.
            </p>
            <form id="adminAuthForm" class="space-y-3">
                <div>
                    <label for="adminPinInput" class="block text-xs font-semibold text-slate-600 mb-1">담당자 전용 비밀번호 4자리 입력</label>
                    <input type="password" id="adminPinInput" placeholder="비밀번호 4자리 입력" required class="w-full rounded-xl border-slate-200 bg-slate-50 px-4 py-3 text-center text-lg tracking-widest font-bold text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 outline-none">
                </div>
                <p id="adminAuthError" class="hidden text-xs text-rose-600 font-semibold text-center">비밀번호가 일치하지 않습니다.</p>
                <button type="submit" class="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 rounded-xl text-sm transition cursor-pointer">
                    담당자 모드 열기
                </button>
            </form>
        </div>
    </div>

    <!-- ============================================== -->
    <!-- MODAL 2: 피드백 작성 및 상태 변경 모달 -->
    <!-- ============================================== -->
    <div id="feedbackModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-lg w-full p-6 shadow-xl space-y-5">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3">
                <div>
                    <h3 class="font-bold text-lg text-slate-900">건의 검토 및 피드백 작성</h3>
                    <p id="feedbackTargetInfo" class="text-xs text-slate-500 mt-0.5">대상: 2학년 3반 홍길동 학생</p>
                </div>
                <button type="button" id="closeFeedbackModalBtn" class="text-slate-400 hover:text-slate-600 p-1 cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- 원문 요약 -->
            <div class="bg-slate-50 rounded-xl p-3.5 border border-slate-200 text-xs space-y-1">
                <p id="feedbackOriginalTitle" class="font-bold text-slate-800"></p>
                <p id="feedbackOriginalContent" class="text-slate-600 line-clamp-3"></p>
            </div>

            <!-- 처리 상태 선택 -->
            <div>
                <label class="block text-xs font-bold text-slate-700 mb-2">진행 상태 선택</label>
                <div class="grid grid-cols-4 gap-2">
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="접수대기" class="peer hidden">
                        <div class="text-center py-2 px-2 rounded-xl border border-slate-200 text-xs font-semibold text-slate-600 peer-checked:bg-slate-800 peer-checked:text-white peer-checked:border-slate-800 transition">⚪ 접수대기</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="검토중" class="peer hidden">
                        <div class="text-center py-2 px-2 rounded-xl border border-slate-200 text-xs font-semibold text-amber-700 peer-checked:bg-amber-500 peer-checked:text-white peer-checked:border-amber-500 transition">🟡 검토중</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="완료" class="peer hidden">
                        <div class="text-center py-2 px-2 rounded-xl border border-slate-200 text-xs font-semibold text-emerald-700 peer-checked:bg-emerald-600 peer-checked:text-white peer-checked:border-emerald-600 transition">🟢 완료</div>
                    </label>
                    <label class="cursor-pointer">
                        <input type="radio" name="feedbackStatus" value="보류" class="peer hidden">
                        <div class="text-center py-2 px-2 rounded-xl border border-slate-200 text-xs font-semibold text-rose-700 peer-checked:bg-rose-600 peer-checked:text-white peer-checked:border-rose-600 transition">🔴 보류</div>
                    </label>
                </div>
            </div>

            <!-- 피드백 내용 입력 -->
            <div>
                <label for="feedbackText" class="block text-xs font-bold text-slate-700 mb-1.5">학생에게 전달할 피드백(답변) 내용</label>
                <textarea id="feedbackText" rows="4" placeholder="검토 결과, 반영 일정 또는 보류 사유를 친절하게 작성해주세요." class="w-full rounded-xl border-slate-200 bg-slate-50 p-3.5 text-sm text-slate-800 focus:bg-white focus:border-indigo-500 focus:ring-2 focus:ring-indigo-200 outline-none resize-none"></textarea>
            </div>

            <!-- 저장 및 개인 카톡 전송 버튼 -->
            <div class="flex flex-col sm:flex-row gap-2.5 pt-1">
                <button type="button" id="saveFeedbackOnlyBtn" class="flex-1 bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-3 px-4 rounded-xl text-sm transition cursor-pointer">
                    저장하기
                </button>
                <button type="button" id="saveAndKakaoFeedbackBtn" class="flex-1 bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] font-bold py-3 px-4 rounded-xl text-sm transition flex items-center justify-center gap-1.5 cursor-pointer">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                        <path d="M12 3C6.48 3 2 6.58 2 11c0 2.84 1.86 5.33 4.65 6.75-.16.59-.59 2.15-.67 2.49-.11.43.16.42.34.3.14-.09 2.19-1.48 3.08-2.09.84.13 1.71.2 2.6.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                    </svg>
                    <span>저장 후 개인 카톡 보내기</span>
                </button>
            </div>
        </div>
    </div>

    <!-- ============================================== -->
    <!-- MODAL 3: 카카오톡 개인문자 전송 공용 모달 -->
    <!-- ============================================== -->
    <div id="kakaoShareModal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-xl space-y-5">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-2 text-emerald-600">
                    <i data-lucide="check-circle-2" class="w-6 h-6"></i>
                    <h3 id="kakaoModalTitle" class="font-bold text-lg text-slate-900">카카오톡 전송 준비 완료</h3>
                </div>
                <button type="button" id="closeKakaoModalBtn" class="text-slate-400 hover:text-slate-600 p-1 rounded-lg cursor-pointer">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <p id="kakaoModalSubtitle" class="text-xs text-slate-600 leading-relaxed">
                아래 메시지 내용을 카카오톡 개인 채팅방으로 전송할 수 있습니다.
            </p>

            <!-- 카카오톡 말풍선 미리보기 -->
            <div class="bg-[#BACEE0] p-4 rounded-xl">
                <div class="bg-[#FEE500] text-[#191919] rounded-xl p-3.5 text-xs leading-relaxed shadow-xs whitespace-pre-wrap font-medium" id="messagePreview"></div>
            </div>

            <div class="space-y-2.5">
                <button type="button" id="openKakaoAppBtn" class="w-full bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] font-bold py-3 px-4 rounded-xl text-sm flex items-center justify-center gap-2 transition shadow-xs cursor-pointer">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                        <path d="M12 3C6.48 3 2 6.58 2 11c0 2.84 1.86 5.33 4.65 6.75-.16.59-.59 2.15-.67 2.49-.11.43.16.42.34.3.14-.09 2.19-1.48 3.08-2.09.84.13 1.71.2 2.6.2 5.52 0 10-3.58 10-8s-4.48-8-10-8z"/>
                    </svg>
                    카카오톡 앱 열어서 개인문자 보내기
                </button>
                <button type="button" id="copyMsgBtn" class="w-full bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold py-2.5 px-4 rounded-xl text-xs flex items-center justify-center gap-1.5 transition cursor-pointer">
                    <i data-lucide="copy" class="w-4 h-4"></i>
                    <span id="copyBtnText">전체 내용 복사하기 (PC 카톡 붙여넣기용)</span>
                </button>
            </div>
        </div>
    </div>

    <!-- JavaScript 로직 (실시간 클라우드 DB 연동 포함) -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, collection, doc, addDoc, updateDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        if (window.lucide) {
            lucide.createIcons();
        }

        // 관리자 비밀번호 설정
        const ADMIN_PIN = "2027";
        let isAdminMode = false;

        // 실시간 데이터베이스 초기화
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'chungju-middle-school';
        const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
        let db = null;
        let auth = null;
        let currentUser = null;

        // 1. 대분류별 소분류 데이터 정의
        const categoryData = {
            "급식 및 매점": [
                "희망 메뉴 신청",
                "배식 시간 및 줄서기 동선 개선",
                "식당 위생 및 정수기 환경 개선",
                "매점 판매 품목 및 운영 건의",
                "기타"
            ],
            "시설 및 환경": [
                "냉난방기(에어컨·히터) 온도 및 고장",
                "화장실 위생 및 비품(휴지·비누) 보충",
                "책걸상·사물함·문고리 등 파손 수리",
                "교내 안전사고 위험 구역 개선",
                "기타"
            ],
            "수업 및 학습": [
                "도서관 희망 도서 및 이용 규칙",
                "수행평가 일정 및 시험 기간 자습 환경",
                "방과후학교 및 진로 체험 프로그램",
                "교실 학습 기자재(빔·태블릿·와이파이)",
                "기타"
            ],
            "교칙 및 학생생활": [
                "교복(생활복·체육복) 및 두발·용모 규정",
                "교내 스마트폰 및 전자기기 사용 규칙",
                "쉬는 시간·점심시간 휴게 공간 확충",
                "등하교 시간 및 교문 지도 건의",
                "기타"
            ],
            "학생자치 및 행사": [
                "체육대회·학교 축제 프로그램 제안",
                "신규 동아리 개설 및 활동 지원",
                "학생회 공약 이행 및 캠페인 아이디어",
                "점심시간 방송 및 이벤트 신청",
                "기타"
            ],
            "기타 및 칭찬해요": [
                "친구·선생님·교직원 칭찬해요 💖",
                "건의 플랫폼(웹/앱) 기능 개선 제안",
                "기타"
            ]
        };

        const categoryMeta = {
            "급식 및 매점": { icon: "🍱", color: "bg-orange-500", lightBg: "bg-orange-50", text: "text-orange-700" },
            "시설 및 환경": { icon: "🏫", color: "bg-blue-500", lightBg: "bg-blue-50", text: "text-blue-700" },
            "수업 및 학습": { icon: "📚", color: "bg-indigo-500", lightBg: "bg-indigo-50", text: "text-indigo-700" },
            "교칙 및 학생생활": { icon: "👔", color: "bg-purple-500", lightBg: "bg-purple-50", text: "text-purple-700" },
            "학생자치 및 행사": { icon: "🎉", color: "bg-pink-500", lightBg: "bg-pink-50", text: "text-pink-700" },
            "기타 및 칭찬해요": { icon: "💡", color: "bg-emerald-500", lightBg: "bg-emerald-50", text: "text-emerald-700" }
        };

        // 기본 예시 데이터
        const defaultSamples = [
            {
                id: "sample-1",
                grade: "2학년",
                classNum: "3반",
                studentName: "김민준",
                mainCategory: "급식 및 매점",
                subCategory: "희망 메뉴 신청",
                title: "수요일 특식으로 로제 떡볶이와 순대 튀김 건의합니다!",
                content: "요즘 날씨가 쌀쌀해져서 따뜻한 분식 메뉴가 나오면 학생들이 정말 좋아할 것 같습니다. 잔반도 줄일 수 있을 것 같아요.",
                status: "완료",
                feedback: "영양사 선생님과 협의하여 다음 달 둘째 주 수요일 중식 메뉴에 반영하기로 확정되었습니다! 좋은 의견 감사합니다.",
                createdAt: "2026.12.09",
                timestamp: 1796800000000
            },
            {
                id: "sample-2",
                grade: "3학년",
                classNum: "1반",
                studentName: "이서연",
                mainCategory: "시설 및 환경",
                subCategory: "화장실 위생 및 비품(휴지·비누) 보충",
                title: "본관 3층 여자화장실 손세정제 리필 요청",
                content: "점심시간 이후에 세면대 2곳의 손세정제가 비어있어서 손을 씻기 불편합니다. 수시로 확인해주시면 감사하겠습니다.",
                status: "검토중",
                feedback: "행정실 주무관님께 전달하여 즉시 리필 조치 중이며, 주간 점검표에 추가하도록 논의하고 있습니다.",
                createdAt: "2026.12.10",
                timestamp: 1796880000000
            }
        ];

        let suggestions = [...defaultSamples];
        let currentEditingId = null;
        let generatedMessageText = "";

        // DOM 요소 참조
        const mainCategorySelect = document.getElementById('mainCategory');
        const subCategorySelect = document.getElementById('subCategory');
        const contentTextarea = document.getElementById('content');
        const charCountSpan = document.getElementById('charCount');
        const suggestionForm = document.getElementById('suggestionForm');
        const suggestionListEl = document.getElementById('suggestionList');
        const totalBadgeCountEl = document.getElementById('totalBadgeCount');
        const filterCategorySelect = document.getElementById('filterCategory');
        const filterStatusSelect = document.getElementById('filterStatus');

        // 담당자 인증 관련 DOM
        const toggleAdminBtn = document.getElementById('toggleAdminBtn');
        const adminBadge = document.getElementById('adminBadge');
        const adminBtnText = document.getElementById('adminBtnText');
        const adminLockIcon = document.getElementById('adminLockIcon');
        const adminAuthModal = document.getElementById('adminAuthModal');
        const closeAdminAuthModalBtn = document.getElementById('closeAdminAuthModalBtn');
        const adminAuthForm = document.getElementById('adminAuthForm');
        const adminPinInput = document.getElementById('adminPinInput');
        const adminAuthError = document.getElementById('adminAuthError');

        // 피드백 모달 관련 DOM
        const feedbackModal = document.getElementById('feedbackModal');
        const closeFeedbackModalBtn = document.getElementById('closeFeedbackModalBtn');
        const feedbackTargetInfo = document.getElementById('feedbackTargetInfo');
        const feedbackOriginalTitle = document.getElementById('feedbackOriginalTitle');
        const feedbackOriginalContent = document.getElementById('feedbackOriginalContent');
        const feedbackText = document.getElementById('feedbackText');
        const saveFeedbackOnlyBtn = document.getElementById('saveFeedbackOnlyBtn');
        const saveAndKakaoFeedbackBtn = document.getElementById('saveAndKakaoFeedbackBtn');

        // 카톡 공유 모달 관련 DOM
        const kakaoShareModal = document.getElementById('kakaoShareModal');
        const closeKakaoModalBtn = document.getElementById('closeKakaoModalBtn');
        const kakaoModalTitle = document.getElementById('kakaoModalTitle');
        const kakaoModalSubtitle = document.getElementById('kakaoModalSubtitle');
        const messagePreview = document.getElementById('messagePreview');
        const openKakaoAppBtn = document.getElementById('openKakaoAppBtn');
        const copyMsgBtn = document.getElementById('copyMsgBtn');
        const copyBtnText = document.getElementById('copyBtnText');

        // ==========================================
        // 실시간 클라우드 데이터 동기화
        // ==========================================
        async function initRealtimeSync() {
            const syncStatusText = document.getElementById('syncStatusText');
            if (!firebaseConfig) {
                if (syncStatusText) syncStatusText.textContent = "로컬 테스트 모드";
                renderSuggestions();
                renderStatistics();
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);

                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    const userCred = await signInWithCustomToken(auth, __initial_auth_token);
                    currentUser = userCred.user;
                } else {
                    const userCred = await signInAnonymously(auth);
                    currentUser = userCred.user;
                }

                if (!currentUser) return;

                const suggestionsRef = collection(db, 'artifacts', appId, 'public', 'data', 'suggestions');
                onSnapshot(suggestionsRef, (snapshot) => {
                    const loaded = [];
                    snapshot.forEach((docSnap) => {
                        loaded.push({
                            id: docSnap.id,
                            ...docSnap.data()
                        });
                    });

                    loaded.sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0));
                    suggestions = loaded.length > 0 ? loaded : [...defaultSamples];

                    renderSuggestions();
                    renderStatistics();
                }, (error) => {
                    console.error("실시간 데이터 수신 오류:", error);
                });
            } catch (err) {
                console.error("클라우드 연결 초기화 오류:", err);
                renderSuggestions();
                renderStatistics();
            }
        }

        // ==========================================
        // 탭 전환 기능
        // ==========================================
        const tabBtns = document.querySelectorAll('.tab-btn');
        const tabContents = {
            board: document.getElementById('tab-board'),
            stats: document.getElementById('tab-stats'),
            guide: document.getElementById('tab-guide')
        };

        tabBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const targetTab = btn.dataset.tab;
                tabBtns.forEach(b => {
                    b.classList.remove('border-indigo-600', 'text-indigo-600');
                    b.classList.add('border-transparent', 'text-slate-500');
                });
                btn.classList.remove('border-transparent', 'text-slate-500');
                btn.classList.add('border-indigo-600', 'text-indigo-600');

                Object.keys(tabContents).forEach(key => {
                    if (key === targetTab) {
                        tabContents[key].classList.remove('hidden');
                    } else {
                        tabContents[key].classList.add('hidden');
                    }
                });

                if (targetTab === 'stats') {
                    renderStatistics();
                }
            });
        });

        // ==========================================
        // 담당자(관리자) 모드 로그인 / 로그아웃
        // ==========================================
        function updateAdminUI() {
            if (isAdminMode) {
                adminBadge.classList.remove('hidden');
                adminBadge.classList.add('inline-flex');
                adminBtnText.textContent = "담당자 로그아웃";
                toggleAdminBtn.classList.remove('bg-slate-50', 'text-slate-700', 'border-slate-200');
                toggleAdminBtn.classList.add('bg-indigo-600', 'text-white', 'border-indigo-600');
                adminLockIcon.setAttribute('data-lucide', 'unlock');
                adminLockIcon.classList.remove('text-slate-500');
                adminLockIcon.classList.add('text-white');
            } else {
                adminBadge.classList.add('hidden');
                adminBadge.classList.remove('inline-flex');
                adminBtnText.textContent = "담당자 로그인";
                toggleAdminBtn.classList.add('bg-slate-50', 'text-slate-700', 'border-slate-200');
                toggleAdminBtn.classList.remove('bg-indigo-600', 'text-white', 'border-indigo-600');
                adminLockIcon.setAttribute('data-lucide', 'lock');
                adminLockIcon.classList.add('text-slate-500');
                adminLockIcon.classList.remove('text-white');
            }
            if (window.lucide) lucide.createIcons();
            renderSuggestions();
        }

        toggleAdminBtn.addEventListener('click', () => {
            if (isAdminMode) {
                isAdminMode = false;
                updateAdminUI();
            } else {
                adminPinInput.value = "";
                adminAuthError.classList.add('hidden');
                adminAuthModal.classList.remove('hidden');
                adminAuthModal.classList.add('flex');
                setTimeout(() => adminPinInput.focus(), 100);
            }
        });

        closeAdminAuthModalBtn.addEventListener('click', () => {
            adminAuthModal.classList.add('hidden');
            adminAuthModal.classList.remove('flex');
        });

        adminAuthForm.addEventListener('submit', (e) => {
            e.preventDefault();
            if (adminPinInput.value.trim() === ADMIN_PIN) {
                isAdminMode = true;
                adminAuthModal.classList.add('hidden');
                adminAuthModal.classList.remove('flex');
                updateAdminUI();
            } else {
                adminAuthError.classList.remove('hidden');
                adminPinInput.value = "";
                adminPinInput.focus();
            }
        });

        // ==========================================
        // 대분류 -> 소분류 연동 및 글자 수 카운트
        // ==========================================
        mainCategorySelect.addEventListener('change', function() {
            const selectedMain = this.value;
            const subList = categoryData[selectedMain] || [];
            subCategorySelect.innerHTML = '<option value="" disabled selected>소분류를 선택하세요</option>';
            subList.forEach(sub => {
                const option = document.createElement('option');
                option.value = sub;
                option.textContent = sub;
                subCategorySelect.appendChild(option);
            });
            subCategorySelect.disabled = false;
            subCategorySelect.classList.remove('bg-slate-100', 'text-slate-500');
            subCategorySelect.classList.add('bg-slate-50', 'text-slate-800');
        });

        contentTextarea.addEventListener('input', function() {
            charCountSpan.textContent = `${this.value.length} / 500자`;
        });

        // ==========================================
        // 건의사항 제출 -> 클라우드 DB 저장 + 카카오톡 모달
        // ==========================================
        suggestionForm.addEventListener('submit', async function(e) {
            e.preventDefault();

            const grade = document.getElementById('grade').value;
            const classNum = document.getElementById('classNum').value;
            const studentName = document.getElementById('studentName').value.trim();
            const mainCat = mainCategorySelect.value;
            const subCat = subCategorySelect.value;
            const title = document.getElementById('title').value.trim();
            const content = contentTextarea.value.trim();

            const today = new Date();
            const dateStr = `${today.getFullYear()}.${String(today.getMonth() + 1).padStart(2, '0')}.${String(today.getDate()).padStart(2, '0')}`;

            const newSuggestionData = {
                grade,
                classNum,
                studentName,
                mainCategory: mainCat,
                subCategory: subCat,
                title,
                content,
                status: "접수대기",
                feedback: "",
                createdAt: dateStr,
                timestamp: Date.now()
            };

            if (db && currentUser) {
                try {
                    const suggestionsRef = collection(db, 'artifacts', appId, 'public', 'data', 'suggestions');
                    await addDoc(suggestionsRef, newSuggestionData);
                } catch (err) {
                    console.error("건의 등록 저장 실패:", err);
                }
            } else {
                suggestions.unshift({ id: String(Date.now()), ...newSuggestionData });
                renderSuggestions();
                renderStatistics();
            }

            suggestionForm.reset();
            subCategorySelect.innerHTML = '<option value="" disabled selected>대분류를 먼저 선택해주세요</option>';
            subCategorySelect.disabled = true;
            subCategorySelect.classList.add('bg-slate-100', 'text-slate-500');
            charCountSpan.textContent = '0 / 500자';

            const msg = `[🏫 충중 학교통(通) 건의 접수]\n\n` +
                        `👤 작성자: ${grade} ${classNum} ${studentName}\n` +
                        `📂 분류: ${mainCat} > ${subCat}\n` +
                        `📌 제목: ${title}\n\n` +
                        `📝 내용:\n${content}`;

            openKakaoShareModal(
                "건의 등록 완료 & 담당자 카톡 전송",
                "실시간 게시판에 등록되었습니다! 담당 선생님(또는 학생회)에게 카톡으로 전달하세요.",
                msg
            );
        });

        // ==========================================
        // 게시판 렌더링 함수
        // ==========================================
        function getStatusBadgeHTML(status) {
            switch (status) {
                case "검토중":
                    return `<span class="inline-flex items-center gap-1 bg-amber-100 text-amber-800 text-xs font-bold px-2.5 py-1 rounded-full">🟡 검토중</span>`;
                case "완료":
                    return `<span class="inline-flex items-center gap-1 bg-emerald-100 text-emerald-800 text-xs font-bold px-2.5 py-1 rounded-full">🟢 완료</span>`;
                case "보류":
                    return `<span class="inline-flex items-center gap-1 bg-rose-100 text-rose-800 text-xs font-bold px-2.5 py-1 rounded-full">🔴 보류</span>`;
                default:
                    return `<span class="inline-flex items-center gap-1 bg-slate-100 text-slate-700 text-xs font-bold px-2.5 py-1 rounded-full">⚪ 접수대기</span>`;
            }
        }

        function escapeHTML(str) {
            if (!str) return "";
            return str.replace(/[&<>"']/g, function(m) {
                return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#039;' }[m];
            });
        }

        function renderSuggestions() {
            const selectedCat = filterCategorySelect.value;
            const selectedStat = filterStatusSelect.value;

            const filtered = suggestions.filter(item => {
                const matchCat = (selectedCat === "ALL" || item.mainCategory === selectedCat);
                const matchStat = (selectedStat === "ALL" || item.status === selectedStat);
                return matchCat && matchStat;
            });

            totalBadgeCountEl.textContent = `${filtered.length}건`;

            if (filtered.length === 0) {
                suggestionListEl.innerHTML = `
                    <div class="bg-white rounded-2xl border border-slate-200 p-10 text-center text-slate-400">
                        <p class="text-sm font-semibold">조건에 해당하는 건의사항이 없습니다.</p>
                    </div>
                `;
                return;
            }

            suggestionListEl.innerHTML = filtered.map(item => {
                const meta = categoryMeta[item.mainCategory] || { icon: "📌", lightBg: "bg-slate-100", text: "text-slate-700" };
                const hasFeedback = item.feedback && item.feedback.trim().length > 0;

                return `
                    <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs hover:border-indigo-200 transition space-y-3.5">
                        <div class="flex flex-wrap items-center justify-between gap-2">
                            <div class="flex flex-wrap items-center gap-1.5">
                                <span class="inline-flex items-center gap-1 ${meta.lightBg} ${meta.text} text-xs font-bold px-2.5 py-1 rounded-lg">
                                    ${meta.icon} ${escapeHTML(item.mainCategory)}
                                </span>
                                <span class="text-xs font-medium text-slate-500 bg-slate-100 px-2.5 py-1 rounded-lg">
                                    ${escapeHTML(item.subCategory)}
                                </span>
                            </div>
                            ${getStatusBadgeHTML(item.status)}
                        </div>

                        <div>
                            <h4 class="font-bold text-slate-900 text-base mb-1">${escapeHTML(item.title)}</h4>
                            <p class="text-sm text-slate-600 leading-relaxed whitespace-pre-line">${escapeHTML(item.content)}</p>
                        </div>

                        ${hasFeedback ? `
                            <div class="bg-indigo-50/70 border border-indigo-100 rounded-xl p-3.5 space-y-1.5">
                                <div class="flex items-center justify-between">
                                    <span class="text-xs font-bold text-indigo-700 flex items-center gap-1.5">
                                        <i data-lucide="corner-down-right" class="w-3.5 h-3.5"></i>
                                        학생자치회 · 학교 피드백 (${item.status})
                                    </span>
                                    ${isAdminMode ? `
                                        <button type="button" onclick="sendFeedbackKakao('${item.id}')" class="inline-flex items-center gap-1 bg-[#FEE500] hover:bg-[#F4DC00] text-[#191919] text-[11px] font-bold px-2.5 py-1 rounded-lg shadow-xs transition cursor-pointer">
                                            <i data-lucide="send" class="w-3 h-3"></i>
                                            학생 개인 카톡 발송
                                        </button>
                                    ` : ''}
                                </div>
                                <p class="text-xs text-slate-700 leading-relaxed pl-5">${escapeHTML(item.feedback)}</p>
                            </div>
                        ` : ''}

                        <div class="pt-2 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
                            <div class="flex items-center gap-2">
                                <span class="font-semibold text-slate-700">${item.grade} ${item.classNum} ${escapeHTML(item.studentName)}</span>
                                <span>•</span>
                                <span>${item.createdAt}</span>
                            </div>

                            ${isAdminMode ? `
                                <div class="flex items-center gap-2">
                                    <button type="button" onclick="openFeedbackModal('${item.id}')" class="inline-flex items-center gap-1.5 text-indigo-600 hover:text-indigo-800 bg-indigo-50 hover:bg-indigo-100 font-semibold px-3 py-1.5 rounded-lg transition cursor-pointer">
                                        <i data-lucide="message-square-plus" class="w-3.5 h-3.5"></i>
                                        상태변경 · 피드백 작성
                                    </button>
                                </div>
                            ` : `
                                <span class="text-[11px] text-slate-400 flex items-center gap-1">
                                    <i data-lucide="lock" class="w-3 h-3"></i>
                                    담당자 답변 대기/관리 영역
                                </span>
                            `}
                        </div>
                    </div>
                `;
            }).join('');

            if (window.lucide) lucide.createIcons();
        }

        filterCategorySelect.addEventListener('change', renderSuggestions);
        filterStatusSelect.addEventListener('change', renderSuggestions);

        // ==========================================
        // 피드백 작성 모달 및 개인 카카오톡 발송
        // ==========================================
        window.openFeedbackModal = function(id) {
            if (!isAdminMode) return;
            const target = suggestions.find(s => String(s.id) === String(id));
            if (!target) return;

            currentEditingId = String(id);
            feedbackTargetInfo.textContent = `대상: ${target.grade} ${target.classNum} ${target.studentName} 학생`;
            feedbackOriginalTitle.textContent = `[${target.mainCategory} > ${target.subCategory}] ${target.title}`;
            feedbackOriginalContent.textContent = target.content;
            feedbackText.value = target.feedback || "";

            const radios = document.querySelectorAll('input[name="feedbackStatus"]');
            radios.forEach(r => {
                r.checked = (r.value === target.status);
            });

            feedbackModal.classList.remove('hidden');
            feedbackModal.classList.add('flex');
        };

        closeFeedbackModalBtn.addEventListener('click', () => {
            feedbackModal.classList.add('hidden');
            feedbackModal.classList.remove('flex');
        });

        async function saveFeedbackData() {
            if (!currentEditingId) return null;
            const target = suggestions.find(s => String(s.id) === String(currentEditingId));
            if (!target) return null;

            const selectedRadio = document.querySelector('input[name="feedbackStatus"]:checked');
            const newStatus = selectedRadio ? selectedRadio.value : target.status;
            const newFeedback = feedbackText.value.trim();

            target.status = newStatus;
            target.feedback = newFeedback;

            if (db && currentUser && !String(currentEditingId).startsWith('sample-')) {
                try {
                    const docRef = doc(db, 'artifacts', appId, 'public', 'data', 'suggestions', String(currentEditingId));
                    await updateDoc(docRef, {
                        status: newStatus,
                        feedback: newFeedback
                    });
                } catch (err) {
                    console.error("피드백 업데이트 오류:", err);
                }
            } else {
                renderSuggestions();
                renderStatistics();
            }

            feedbackModal.classList.add('hidden');
            feedbackModal.classList.remove('flex');
            return target;
        }

        saveFeedbackOnlyBtn.addEventListener('click', async () => {
            await saveFeedbackData();
        });

        saveAndKakaoFeedbackBtn.addEventListener('click', async () => {
            const updatedItem = await saveFeedbackData();
            if (updatedItem) {
                sendFeedbackKakao(updatedItem.id);
            }
        });

        window.sendFeedbackKakao = function(id) {
            const item = suggestions.find(s => String(s.id) === String(id));
            if (!item) return;

            const statusEmoji = {
                "접수대기": "⚪",
                "검토중": "🟡",
                "완료": "🟢",
                "보류": "🔴"
            }[item.status] || "📌";

            const feedbackContent = item.feedback ? item.feedback : "현재 담당 부서에서 내용을 확인하고 있습니다.";

            const msg = `[🏫 충중 학교통(通) 피드백 알림]\n\n` +
                        `👋 ${item.grade} ${item.classNum} ${item.studentName} 학생, 안녕하세요!\n` +
                        `건의해주신 내용에 대한 처리 결과를 안내해 드립니다.\n\n` +
                        `📌 건의 제목: ${item.title}\n` +
                        `📊 처리 상태: ${statusEmoji} [${item.status}]\n\n` +
                        `💬 학교(학생회) 답변:\n${feedbackContent}`;

            openKakaoShareModal(
                `${item.studentName} 학생에게 피드백 카톡 보내기`,
                "아래 피드백 내용을 학생 개인 카카오톡으로 전송합니다.",
                msg
            );
        };

        // ==========================================
        // 카카오톡 전송 모달 제어 및 클립보드 복사
        // ==========================================
        function openKakaoShareModal(title, subtitle, text) {
            kakaoModalTitle.textContent = title;
            kakaoModalSubtitle.textContent = subtitle;
            generatedMessageText = text;
            messagePreview.textContent = text;
            copyBtnText.textContent = "전체 내용 복사하기 (PC 카톡 붙여넣기용)";
            kakaoShareModal.classList.remove('hidden');
            kakaoShareModal.classList.add('flex');
        }

        closeKakaoModalBtn.addEventListener('click', () => {
            kakaoShareModal.classList.add('hidden');
            kakaoShareModal.classList.remove('flex');
        });

        function copyToClipboard(text) {
            const textarea = document.createElement('textarea');
            textarea.value = text;
            textarea.style.position = 'fixed';
            textarea.style.opacity = '0';
            document.body.appendChild(textarea);
            textarea.select();
            try {
                document.execCommand('copy');
            } catch (err) {
                console.error('클립보드 복사 실패:', err);
            }
            document.body.removeChild(textarea);
        }

        copyMsgBtn.addEventListener('click', () => {
            copyToClipboard(generatedMessageText);
            copyBtnText.textContent = "✅ 복사 완료! 카카오톡 대화창에 붙여넣기 하세요";
            setTimeout(() => {
                copyBtnText.textContent = "전체 내용 복사하기 (PC 카톡 붙여넣기용)";
            }, 3000);
        });

        openKakaoAppBtn.addEventListener('click', () => {
            copyToClipboard(generatedMessageText);
            const encodedMsg = encodeURIComponent(generatedMessageText);
            window.location.href = `kakaotalk://msg/text/${encodedMsg}`;
        });

        // ==========================================
        // 분야별 통계 대시보드 렌더링
        // ==========================================
        function renderStatistics() {
            const total = suggestions.length;
            const reviewing = suggestions.filter(s => s.status === "검토중").length;
            const completed = suggestions.filter(s => s.status === "완료").length;
            const pendingOrHold = suggestions.filter(s => s.status === "접수대기" || s.status === "보류").length;

            document.getElementById('statTotal').textContent = `${total}건`;
            document.getElementById('statReviewing').textContent = `${reviewing}건`;
            document.getElementById('statCompleted').textContent = `${completed}건`;
            document.getElementById('statPendingOrHold').textContent = `${pendingOrHold}건`;

            const chartContainer = document.getElementById('categoryStatsChart');
            const categories = Object.keys(categoryData);

            chartContainer.innerHTML = categories.map(cat => {
                const count = suggestions.filter(s => s.mainCategory === cat).length;
                const percent = total > 0 ? Math.round((count / total) * 100) : 0;
                const meta = categoryMeta[cat];

                return `
                    <div class="space-y-1.5">
                        <div class="flex items-center justify-between text-xs font-bold">
                            <span class="text-slate-700">${meta.icon} ${cat}</span>
                            <span class="text-slate-900">${count}건 <span class="text-slate-400 font-normal">(${percent}%)</span></span>
                        </div>
                        <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
                            <div class="h-full ${meta.color} rounded-full progress-bar" style="width: ${percent}%"></div>
                        </div>
                    </div>
                `;
            }).join('');

            const gradeContainer = document.getElementById('gradeStatsContainer');
            const grades = ["1학년", "2학년", "3학년"];
            gradeContainer.innerHTML = grades.map(g => {
                const count = suggestions.filter(s => s.grade === g).length;
                const percent = total > 0 ? Math.round((count / total) * 100) : 0;
                return `
                    <div class="bg-slate-50 rounded-xl p-4 border border-slate-100 flex items-center justify-between">
                        <div>
                            <p class="text-xs font-semibold text-slate-500">${g}</p>
                            <p class="text-lg font-extrabold text-slate-800 mt-0.5">${count}건</p>
                        </div>
                        <span class="text-xs font-bold text-indigo-600 bg-indigo-100/70 px-2.5 py-1 rounded-lg">${percent}%</span>
                    </div>
                `;
            }).join('');
        }

        // 초기 실행
        initRealtimeSync();
    </script>
</body>
</html>
