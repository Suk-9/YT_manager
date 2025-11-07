/*
  이 파일은 index.html의 <script type="module"> 태그에 있던 
  모든 JavaScript 로직을 그대로 가져온 것입니다.
*/

// Firebase SDK 임포트
import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
import { 
    getAuth, 
    signInAnonymously, 
    onAuthStateChanged,
    signInWithCustomToken
} from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
import { 
    getFirestore, 
    collection, 
    doc, 
    addDoc, 
    updateDoc, 
    deleteDoc, 
    onSnapshot, 
    query, 
    where, 
    serverTimestamp,
    setLogLevel
} from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

// -----------------------------------------------------------------
// ▼▼▼ [필수] 1. 사용자 설정: Firebase 및 Gemini API 키 ▼▼▼
// -----------------------------------------------------------------

// 1. Firebase 프로젝트 설정에서 복사한 `firebaseConfig` 객체 정보를
//    따옴표(' ') 안에 붙여넣으세요.
const firebaseConfigString = typeof __firebase_config !== 'undefined' 
    ? __firebase_config 
    : '{"apiKey": "AIzaSyBIUISaZmdGgpuApIKOcJHvT3c0Wg-GZfQ","authDomain": "gen-lang-client-0709776684.firebaseapp.com","projectId": "gen-lang-client-0709776684","storageBucket": "gen-lang-client-0709776684.firebasestorage.app","messagingSenderId": "91841673987","appId": "1:91841673987:web:788c9816f4d2ec2bda0736","measurementId": "G-FNJDBVNPEB"}'; // <-- 1. 여기에 Firebase config JSON을 붙여넣으세요.

// 2. Google AI Studio에서 발급받은 Gemini API 키를
//    따옴표(' ') 안에 붙여넣으세요.
const GEMINI_API_KEY = typeof __gemini_api_key !== 'undefined'
    ? __gemini_api_key
    : 'AIzaSyCSlCk47TcmppDvxYOx-wJJygia9xohcAA'; // <-- 2. 여기에 Gemini API 키를 붙여넣으세요.

// -----------------------------------------------------------------
// ▲▲▲ [필수] 1. 사용자 설정: Firebase 및 Gemini API 키 ▲▲▲
// -----------------------------------------------------------------

// 전역 변수
let db, auth, appId, userId;
let allFolders = [];
let allSummaries = [];
let currentFilter = { type: 'all', id: 'all' };
let currentSelectedSummaryId = null;
let authUnsubscribe, foldersUnsubscribe, summariesUnsubscribe;

// DOM 요소 캐시
const el = {
    userIdDisplay: document.getElementById('user-id-display'),
    searchInput: document.getElementById('search-input'),
    urlInput: document.getElementById('youtube-url-input'),
    summarizeButton: document.getElementById('summarize-button'),
    newFolderButton: document.getElementById('new-folder-button'),
    folderList: document.getElementById('folder-list'),
    tagList: document.getElementById('tag-list'),
    summaryListTitle: document.getElementById('summary-list-title'),
    summaryList: document.getElementById('summary-list'),
    detailPanel: document.getElementById('detail-panel'),
    detailPlaceholder: document.getElementById('detail-placeholder'),
    detailContent: document.getElementById('detail-content'),
    detailTitle: document.getElementById('detail-title'),
    detailUrl: document.getElementById('detail-url'),
    detailSummary: document.getElementById('detail-summary'),
    detailTagList: document.getElementById('detail-tag-list'),
    detailTagInput: document.getElementById('detail-tag-input'),
    detailMemo: document.getElementById('detail-memo'),
    detailMemoSave: document.getElementById('detail-memo-save'),
    detailChapters: document.getElementById('detail-chapters'),
    modalBackdrop: document.getElementById('modal-backdrop'),
    modalContent: document.getElementById('modal-content'),
};

/**
 * 1. 애플리케이션 초기화
 */
function main() {
    setLogLevel('Debug'); // Firestore 디버그 로그 활성화

    if (!firebaseConfigString || !GEMINI_API_KEY) {
        showModal("error", "<strong>[필수] 설정이 필요합니다.</strong><br>app.js 파일의 코드 상단에 `firebaseConfigString`과 `GEMINI_API_KEY`를 입력해주세요.");
        return;
    }
    if (!isValidJson(firebaseConfigString)) {
        showModal("error", "<strong>Firebase 설정 오류:</strong><br> `firebaseConfigString`이 유효한 JSON 형식이 아닙니다. Firebase 콘솔에서 복사한 원본을 따옴표 안에 정확히 붙여넣었는지 확인하세요.");
        return;
    }

    try {
        const firebaseConfig = JSON.parse(firebaseConfigString);
        const app = initializeApp(firebaseConfig);
        auth = getAuth(app);
        db = getFirestore(app);
        appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

        initializeAuth();
        addEventListeners();
    } catch (error) {
        console.error("Firebase 초기화 실패:", error);
        showModal("error", `Firebase 초기화 실패: ${error.message}. <br>firebaseConfigString 값을 확인해주세요.`);
    }
}

/**
 * 2. Firebase 인증 처리
 */
async function initializeAuth() {
    // 기존 리스너가 있다면 해제
    if (authUnsubscribe) authUnsubscribe();

    authUnsubscribe = onAuthStateChanged(auth, async (user) => {
        if (user) {
            console.log("인증 성공. User ID:", user.uid);
            userId = user.uid;
            el.userIdDisplay.textContent = `UserID: ${userId.substring(0, 8)}...`;
            el.userIdDisplay.title = `User ID: ${userId}`;
            loadData(); // 인증된 사용자로 데이터 로드
        } else {
            console.log("로그인한 사용자 없음. 익명 또는 토큰 로그인 시도.");
            try {
                if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                    await signInWithCustomToken(auth, __initial_auth_token);
                } else {
                    await signInAnonymously(auth);
                }
                // onAuthStateChanged가 다시 트리거될 것임
            } catch (error) {
                console.error("익명/토큰 로그인 실패:", error);
                showModal("error", `인증 실패: ${error.message}`);
            }
        }
    });
}

/**
 * 3. Firestore 데이터 로드 (실시간)
 */
function loadData() {
    if (!userId) return;
    console.log("데이터 로드 시작...");

    // 기존 구독 해제
    if (foldersUnsubscribe) foldersUnsubscribe();
    if (summariesUnsubscribe) summariesUnsubscribe();

    const foldersPath = `artifacts/${appId}/users/${userId}/folders`;
    const summariesPath = `artifacts/${appId}/users/${userId}/summaries`;

    // 폴더 로드
    const qFolders = query(collection(db, foldersPath));
    foldersUnsubscribe = onSnapshot(qFolders, (snapshot) => {
        allFolders = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        allFolders.sort((a, b) => a.name.localeCompare(b.name)); // 가나다순 정렬
        renderFolders();
    }, (error) => console.error("폴더 로드 실패:", error));

    // 요약 로드
    const qSummaries = query(collection(db, summariesPath));
    summariesUnsubscribe = onSnapshot(qSummaries, (snapshot) => {
        allSummaries = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
        allSummaries.sort((a, b) => (b.createdAt?.seconds || 0) - (a.createdAt?.seconds || 0)); // 최신순 정렬
        renderTags();
        renderSummaries();
        // 상세 패널이 열려있으면 새로고침
        if (currentSelectedSummaryId) {
            const updatedSummary = allSummaries.find(s => s.id === currentSelectedSummaryId);
            if (updatedSummary) {
                renderDetailPanel(updatedSummary);
            } else {
                // 요약이 삭제된 경우
                closeDetailPanel();
            }
        }
    }, (error) => console.error("요약 로드 실패:", error));
}

/**
 * 4. UI 렌더링 함수
 */

// (좌측) 폴더 목록 렌더링
function renderFolders() {
    // '모든 요약' 제외한 나머지 li 제거
    const existingLis = el.folderList.querySelectorAll("li:not(:first-child)");
    existingLis.forEach(li => li.remove());

    allFolders.forEach(folder => {
        const li = document.createElement('li');
        const a = document.createElement('a');
        a.href = "#";
        a.className = "flex items-center space-x-2 p-2 rounded-lg hover:bg-slate-100 text-slate-600";
        a.dataset.filterType = "folder";
        a.dataset.filterId = folder.id;
        a.innerHTML = `<span>📂</span> <span>${escapeHTML(folder.name)}</span>`;
        li.appendChild(a);
        el.folderList.appendChild(li);
    });
}

// (좌측) 태그 목록 렌더링
function renderTags() {
    const tagCounts = allSummaries.reduce((acc, summary) => {
        (summary.tags || []).forEach(tag => {
            acc[tag] = (acc[tag] || 0) + 1;
        });
        return acc;
    }, {});

    const sortedTags = Object.keys(tagCounts).sort();
    el.tagList.innerHTML = sortedTags.map(tag => `
        <span data-filter-type="tag" data-filter-id="${escapeHTML(tag)}" class="cursor-pointer text-xs font-medium bg-gray-100 text-gray-600 px-2.5 py-1 rounded-full hover:bg-gray-200">
            #${escapeHTML(tag)} (${tagCounts[tag]})
        </span>
    `).join('');
}

// (중앙) 요약 노트 목록 렌더링 (필터링 적용)
function renderSummaries() {
    const searchTerm = el.searchInput.value.toLowerCase();
    let filteredSummaries = allSummaries;

    // 1. 필터링 (폴더/태그/전체)
    if (currentFilter.type === 'folder') {
        filteredSummaries = allSummaries.filter(s => s.folderId === currentFilter.id);
        const folderName = allFolders.find(f => f.id === currentFilter.id)?.name || "알 수 없는 폴더";
        el.summaryListTitle.textContent = `📂 ${folderName} (${filteredSummaries.length}개)`;
    } else if (currentFilter.type === 'tag') {
        filteredSummaries = allSummaries.filter(s => (s.tags || []).includes(currentFilter.id));
        el.summaryListTitle.textContent = `#${currentFilter.id} (${filteredSummaries.length}개)`;
    } else {
        el.summaryListTitle.textContent = `📂 모든 요약 (${allSummaries.length}개)`;
    }

    // 2. 검색 (필터링된 결과 내에서)
    if (searchTerm) {
        filteredSummaries = filteredSummaries.filter(s =>
            (s.videoTitle?.toLowerCase() || '').includes(searchTerm) ||
            (s.overallSummary?.toLowerCase() || '').includes(searchTerm) ||
            (s.memo?.toLowerCase() || '').includes(searchTerm) ||
            (s.tags || []).some(tag => tag.toLowerCase().includes(searchTerm))
        );
        el.summaryListTitle.textContent += ` (검색됨: ${filteredSummaries.length}개)`;
    }

    // 3. HTML 렌더링
    el.summaryList.innerHTML = filteredSummaries.map(summary => `
        <div data-summary-id="${summary.id}" class="summary-card bg-white rounded-lg shadow-sm border ${currentSelectedSummaryId === summary.id ? 'border-blue-500 border-2 shadow-md' : 'border-slate-200'} p-4 cursor-pointer hover:shadow-md transition-shadow">
            <h3 class="font-bold text-lg mb-1 ${currentSelectedSummaryId === summary.id ? 'text-blue-700' : ''}">${escapeHTML(summary.videoTitle) || '제목 없음'}</h3>
            <p class="text-sm text-slate-600 mb-3 line-clamp-2">
                ${escapeHTML(summary.overallSummary) || '요약 없음'}
            </p>
            <div class="flex flex-wrap gap-1.5 mb-3">
                ${(summary.tags || []).map(tag => `
                    <span class="text-xs font-medium bg-gray-100 text-gray-600 px-2 py-0.5 rounded-full">#${escapeHTML(tag)}</span>
                `).join('')}
            </div>
            <div class="flex justify-between items-center text-sm">
                <select data-summary-id="${summary.id}" class="folder-move-select text-xs bg-slate-100 rounded p-1 border border-slate-300 focus:outline-none focus:ring-1 focus:ring-blue-500">
                    <option value="">폴더 이동...</option>
                    ${allFolders.map(f => `<option value="${f.id}" ${summary.folderId === f.id ? 'selected' : ''}>${escapeHTML(f.name)}</option>`).join('')}
                </select>
                <button data-summary-id="${summary.id}" class="delete-summary-button text-xs text-red-500 hover:text-red-700">삭제</button>
            </div>
        </div>
    `).join('');
}

// (우측) 상세 패널 렌더링
function renderDetailPanel(summary) {
    if (!summary) {
        closeDetailPanel();
        return;
    }
    
    currentSelectedSummaryId = summary.id;
    
    el.detailPlaceholder.classList.add('hidden');
    el.detailContent.classList.remove('hidden');

    el.detailTitle.textContent = summary.videoTitle || '제목 없음';
    el.detailUrl.innerHTML = `<a href="${summary.videoUrl}" target="_blank" class="hover:underline">${summary.videoUrl}</a> <button id="copy-url-button" class="ml-2 text-xs">🔗</button>`;
    
    // URL 복사 버튼 이벤트
    const copyButton = document.getElementById('copy-url-button');
    if (copyButton) {
        copyButton.onclick = () => copyToClipboard(summary.videoUrl, copyButton);
    }

    el.detailSummary.textContent = summary.overallSummary || '';
    el.detailMemo.value = summary.memo || '';
    
    // 태그 렌더링
    el.detailTagList.innerHTML = (summary.tags || []).map(tag => `
        <span class="flex items-center text-sm font-medium bg-gray-100 text-gray-600 px-3 py-1 rounded-full">
            ${escapeHTML(tag)}
            <button data-tag-name="${escapeHTML(tag)}" class="remove-tag-button ml-1.5 text-gray-500 hover:text-gray-700">&times;</button>
        </span>
    `).join('');

    // 챕터 렌더링
    let chapters = [];
    if (typeof summary.chapters === 'string') {
        try {
            chapters = JSON.parse(summary.chapters);
        } catch (e) { console.error("챕터 파싱 오류:", e); }
    } else if (Array.isArray(summary.chapters)) {
        chapters = summary.chapters; // 이미 객체 배열인 경우 (예: 새 요약)
    }
    
    el.detailChapters.innerHTML = chapters.map(chapter => `
        <li class="border-b pb-2">
            <span class="font-mono text-xs text-blue-600 bg-blue-100 rounded px-1.5 py-0.5">${escapeHTML(chapter.timestamp || '00:00')}</span>
            <strong class="text-sm ml-1">${escapeHTML(chapter.title || '챕터 제목')}</strong>
            <p class="text-sm text-slate-600 mt-1 pl-2">${escapeHTML(chapter.summary || '챕터 요약')}</p>
        </li>
    `).join('');
    
    // 활성화된 카드 스타일 업데이트
    renderSummaries();
}

function closeDetailPanel() {
    currentSelectedSummaryId = null;
    el.detailPlaceholder.classList.remove('hidden');
    el.detailContent.classList.add('hidden');
    renderSummaries(); // 선택 해제 반영
}

/**
 * 5. 이벤트 리스너 바인딩
 */
function addEventListeners() {
    // 헤더
    el.summarizeButton.addEventListener('click', handleSummaryRequest);
    el.searchInput.addEventListener('input', () => renderSummaries());

    // 좌측 패널 (이벤트 위임)
    el.newFolderButton.addEventListener('click', handleNewFolder);
    el.folderList.addEventListener('click', handleFilterClick);
    el.tagList.addEventListener('click', handleFilterClick);

    // 중앙 패널 (이벤트 위임)
    el.summaryList.addEventListener('click', (e) => {
        const card = e.target.closest('.summary-card');
        if (e.target.classList.contains('delete-summary-button')) {
            handleDeleteSummary(e.target.dataset.summaryId);
        } else if (card) {
            handleSummaryClick(card.dataset.summaryId);
        }
    });
    el.summaryList.addEventListener('change', (e) => {
        if (e.target.classList.contains('folder-move-select')) {
            handleMoveFolder(e.target.dataset.summaryId, e.target.value);
        }
    });

    // 우측 패널
    el.detailMemoSave.addEventListener('click', handleSaveMemo);
    el.detailTagInput.addEventListener('keydown', handleAddTag);
    el.detailTagList.addEventListener('click', (e) => {
        if (e.target.classList.contains('remove-tag-button')) {
            handleRemoveTag(e.target.dataset.tagName);
        }
    });
}

/**
 * 6. 핵심 로직 핸들러
 */

// 새 요약 요청 시작
async function handleSummaryRequest() {
    const url = el.urlInput.value.trim();
    if (!url) {
        showModal("error", "YouTube URL을 입력해주세요.");
        return;
    }
    
    showModal("loading", "Gemini AI가 영상을 요약 중입니다...<br>영상 길이에 따라 최대 1~2분 소요될 수 있습니다.");

    try {
        const summaryData = await callGeminiAPI(url);
        showSaveModal(summaryData, url); // 요약 성공 시 저장 모달 표시
    } catch (error) {
        console.error("Gemini API 호출 실패:", error);
        showModal("error", `요약 실패: ${error.message}`);
    }
}

// Gemini API 호출 (JSON 모드)
async function callGeminiAPI(youtubeUrl) {
    const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${GEMINI_API_KEY}`;
    
    // Gemini에게 요청할 JSON 스키마 (릴리스 AI와 유사한 구조)
    const schema = {
        type: "OBJECT",
        properties: {
            videoTitle: { type: "STRING" },
            overallSummary: { type: "STRING" },
            chapters: {
                type: "ARRAY",
                items: {
                    type: "OBJECT",
                    properties: {
                        timestamp: { type: "STRING" },
                        title: { type: "STRING" },
                        summary: { type: "STRING" }
                    }
                }
            }
        }
    };

    const payload = {
        contents: [{
            parts: [{ text: `다음 YouTube 영상을 분석하고, 릴리스(Lilys) AI 스타일의 요약 노트를 생성해줘. 영상 제목, 전체 핵심 요약(3문장 이내), 그리고 주요 챕터별(타임스탬프, 소제목, 상세 요약 포함)로 구조화해줘. 영상 링크: ${youtubeUrl}` }]
        }],
        generationConfig: {
            responseMimeType: "application/json",
            responseSchema: schema
        }
    };

    // Exponential backoff
    let response;
    let retries = 3;
    let delay = 1000;
    for (let i = 0; i < retries; i++) {
        try {
            response = await fetch(apiUrl, {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(payload)
            });
            if (response.ok) break;
            if (response.status === 429 || response.status >= 500) {
                 // 429 (Too Many Requests) or 5xx (Server Error)
                if (i === retries - 1) throw new Error(`API 요청 실패 (Status: ${response.status})`);
                await new Promise(resolve => setTimeout(resolve, delay));
                delay *= 2; // 1s, 2s, 4s
            } else {
                // 4xx client errors (e.g., bad API key)
                const errorData = await response.json();
                throw new Error(errorData.error?.message || `API 오류 (Status: ${response.status})`);
            }
        } catch (error) {
            if (i === retries - 1) throw error;
            await new Promise(resolve => setTimeout(resolve, delay));
            delay *= 2;
        }
    }

    const result = await response.json();

    if (!result.candidates || !result.candidates[0].content?.parts[0]?.text) {
        console.error("Gemini 응답 오류:", result);
        throw new Error("Gemini API가 유효한 요약 데이터를 반환하지 않았습니다. (JSON 스키마 모드 실패)");
    }

    try {
        // API는 JSON *문자열*을 반환하므로 파싱 필요
        const summaryData = JSON.parse(result.candidates[0].content.parts[0].text);
        return summaryData;
    } catch (e) {
        console.error("Gemini JSON 파싱 오류:", e, result.candidates[0].content.parts[0].text);
        throw new Error("Gemini가 반환한 JSON 데이터 파싱에 실패했습니다.");
    }
}

// 새 요약 저장 (Firestore)
async function handleSaveNewSummary(summaryData, url, folderId) {
    if (!userId) {
        showModal("error", "로그인이 필요합니다. (인증 정보 없음)");
        return;
    }
    if (!folderId) {
        showModal("error", "저장할 폴더를 선택하세요.");
        return;
    }
    
    showModal("loading", "요약 노트를 저장 중입니다...");
    
    try {
        const summariesPath = `artifacts/${appId}/users/${userId}/summaries`;
        const docRef = await addDoc(collection(db, summariesPath), {
            videoTitle: summaryData.videoTitle || '제목 없음',
            overallSummary: summaryData.overallSummary || '',
            // chapters는 객체 배열이므로 Firestore 저장을 위해 JSON 문자열화
            chapters: JSON.stringify(summaryData.chapters || []), 
            videoUrl: url,
            folderId: folderId,
            tags: [], // 초기 태그는 비어있음
            memo: "", // 초기 메모는 비어있음
            createdAt: serverTimestamp()
        });
        
        showModal("success", "요약 노트가 성공적으로 저장되었습니다.", 1500);
        handleSummaryClick(docRef.id); // 저장 후 바로 상세 보기
        el.urlInput.value = ""; // 입력창 비우기

    } catch (error) {
        console.error("Firestore 저장 실패:", error);
        showModal("error", `저장 실패: ${error.message}`);
    }
}

// 새 폴더 생성 (모달 사용)
function handleNewFolder() {
    const content = `
        <h3 class="text-lg font-bold mb-4">새 폴더 만들기</h3>
        <label for="new-folder-name" class="block text-sm font-medium text-slate-700 mb-1">폴더 이름</label>
        <input type="text" id="new-folder-name" class="w-full p-2 border border-slate-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500" placeholder="폴더 이름을 입력하세요...">
        <div class="flex justify-end space-x-2 mt-4">
            <button id="cancel-new-folder-button" class="bg-slate-200 text-slate-700 px-4 py-2 rounded-lg hover:bg-slate-300">취소</button>
            <button id="confirm-new-folder-button" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">생성하기</button>
        </div>
    `;
    showModal("custom", content);

    const input = document.getElementById('new-folder-name');
    input.focus(); // 입력창에 자동 포커스

    document.getElementById('confirm-new-folder-button').onclick = async () => {
        const folderName = input.value.trim();
        if (folderName) {
            try {
                showModal("loading", "폴더 생성 중...");
                const foldersPath = `artifacts/${appId}/users/${userId}/folders`;
                await addDoc(collection(db, foldersPath), {
                    name: folderName,
                    createdAt: serverTimestamp()
                });
                showModal("success", "폴더가 생성되었습니다.", 1500);
            } catch (error) {
                console.error("새 폴더 생성 실패:", error);
                showModal("error", `폴더 생성 실패: ${error.message}`);
            }
        } else {
            showModal("error", "폴더 이름을 입력해주세요.");
            // 모달을 닫지 않고 오류 메시지만 표시 (다시 입력 유도)
            setTimeout(() => handleNewFolder(), 1500); // 1.5초 후 다시 폴더 생성 모달 띄우기
        }
    };
    document.getElementById('cancel-new-folder-button').onclick = () => hideModal();
    input.onkeydown = (e) => {
        if (e.key === 'Enter') document.getElementById('confirm-new-folder-button').click();
    };
}

// 필터 변경 (좌측 패널 클릭)
function handleFilterClick(e) {
    const filterTarget = e.target.closest('[data-filter-type]');
    if (!filterTarget) return;

    e.preventDefault();
    
    currentFilter.type = filterTarget.dataset.filterType;
    currentFilter.id = filterTarget.dataset.filterId;

    // 모든 활성 스타일 제거
    document.querySelectorAll('#folder-list a, #tag-list span').forEach(el => {
        el.classList.remove('bg-blue-100', 'text-blue-700', 'font-semibold');
        if (el.tagName === 'A') el.classList.add('hover:bg-slate-100', 'text-slate-600');
    });

    // 클릭된 항목에 활성 스타일 적용
    filterTarget.classList.add('bg-blue-100', 'text-blue-700', 'font-semibold');
    if (filterTarget.tagName === 'A') filterTarget.classList.remove('hover:bg-slate-100', 'text-slate-600');

    renderSummaries();
    closeDetailPanel();
}

// 요약 카드 클릭 (상세 보기)
function handleSummaryClick(summaryId) {
    const summary = allSummaries.find(s => s.id === summaryId);
    if (summary) {
        renderDetailPanel(summary);
    }
}

// 요약 삭제 (모달 사용)
function handleDeleteSummary(summaryId) {
    const summary = allSummaries.find(s => s.id === summaryId);
    const title = summary ? escapeHTML(summary.videoTitle) : "이 요약";

    const content = `
        <h3 class="text-lg font-bold mb-4 text-red-600">요약 삭제 확인</h3>
        <p class="mb-4">정말로 <strong>"${title}"</strong> 요약을 삭제하시겠습니까?<br>이 작업은 되돌릴 수 없습니다.</p>
        <div class="flex justify-end space-x-2 mt-4">
            <button id="cancel-delete-button" class="bg-slate-200 text-slate-700 px-4 py-2 rounded-lg hover:bg-slate-300">취소</button>
            <button id="confirm-delete-button" class="bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700">삭제하기</button>
        </div>
    `;
    showModal("custom", content);

    document.getElementById('confirm-delete-button').onclick = async () => {
        try {
            showModal("loading", "삭제 중...");
            const summaryPath = `artifacts/${appId}/users/${userId}/summaries/${summaryId}`;
            await deleteDoc(doc(db, summaryPath));
            
            if (currentSelectedSummaryId === summaryId) {
                closeDetailPanel();
            }
            showModal("success", "요약이 삭제되었습니다.", 1500);
            // onSnapshot이 자동으로 renderSummaries()를 호출하여 UI를 갱신합니다.
        } catch (error) {
            console.error("삭제 실패:", error);
            showModal("error", `삭제 실패: ${error.message}`);
        }
    };
    document.getElementById('cancel-delete-button').onclick = () => hideModal();
}

// 폴더 이동
async function handleMoveFolder(summaryId, folderId) {
    if (!folderId) return; // "폴더 이동..." 선택 시 무시
    try {
        const summaryPath = `artifacts/${appId}/users/${userId}/summaries/${summaryId}`;
        await updateDoc(doc(db, summaryPath), {
            folderId: folderId
        });
        // onSnapshot이 자동으로 UI를 갱신합니다.
    } catch (error) {
        console.error("폴더 이동 실패:", error);
        showModal("error", `폴더 이동 실패: ${error.message}`);
    }
}

// 메모 저장
async function handleSaveMemo() {
    if (!currentSelectedSummaryId) return;
    const newMemo = el.detailMemo.value;
    try {
        const summaryPath = `artifacts/${appId}/users/${userId}/summaries/${currentSelectedSummaryId}`;
        await updateDoc(doc(db, summaryPath), {
            memo: newMemo
        });
        showModal("success", "메모가 저장되었습니다.", 1000);
    } catch (error) {
        console.error("메모 저장 실패:", error);
        showModal("error", `메모 저장 실패: ${error.message}`);
    }
}

// 태그 추가
async function handleAddTag(e) {
    if (e.key !== 'Enter' || !currentSelectedSummaryId) return;
    
    const newTag = el.detailTagInput.value.trim().toLowerCase().replace(/[^a-z0-9가-힣-]/g, ''); // 특수문자 제거, 소문자화
    if (!newTag) return;

    const summary = allSummaries.find(s => s.id === currentSelectedSummaryId);
    if (!summary) return;
    
    const currentTags = summary.tags || [];
    if (currentTags.includes(newTag)) {
        el.detailTagInput.value = ""; // 이미 있으면 입력창만 비움
        return;
    }

    const updatedTags = [...currentTags, newTag];
    try {
        const summaryPath = `artifacts/${appId}/users/${userId}/summaries/${currentSelectedSummaryId}`;
        await updateDoc(doc(db, summaryPath), {
            tags: updatedTags
        });
        el.detailTagInput.value = ""; // onSnapshot이 UI를 갱신
    } catch (error) {
        console.error("태그 추가 실패:", error);
        showModal("error", `태그 추가 실패: ${error.message}`);
    }
}

// 태그 삭제
async function handleRemoveTag(tagName) {
    if (!currentSelectedSummaryId) return;
    
    const summary = allSummaries.find(s => s.id === currentSelectedSummaryId);
    if (!summary) return;

    const updatedTags = (summary.tags || []).filter(t => t !== tagName);
    try {
        const summaryPath = `artifacts/${appId}/users/${userId}/summaries/${currentSelectedSummaryId}`;
        await updateDoc(doc(db, summaryPath), {
            tags: updatedTags
        });
        // onSnapshot이 UI를 갱신
    } catch (error) {
        console.error("태그 삭제 실패:", error);
        showModal("error", `태그 삭제 실패: ${error.message}`);
    }
}


/**
 * 7. 유틸리티 함수
 */

// 새 요약 저장 모달 표시
function showSaveModal(summaryData, url) {
    const folderOptions = allFolders.length > 0
        ? allFolders.map(f => `<option value="${f.id}">${escapeHTML(f.name)}</option>`).join('')
        : '<option value="">폴더 없음. 먼저 폴더를 생성하세요.</option>';
    
    const content = `
        <h3 class="text-lg font-bold mb-2">요약 완료: ${escapeHTML(summaryData.videoTitle || '제목 없음')}</h3>
        <p class="text-sm bg-slate-50 p-3 rounded-lg mb-4 line-clamp-3">${escapeHTML(summaryData.overallSummary || '')}</p>
        <h4 class="font-semibold mb-2">어느 폴더에 저장할까요?</h4>
        <select id="save-folder-select" class="w-full p-2 border border-slate-300 rounded-lg mb-4">
            ${folderOptions}
        </select>
        <div class="flex justify-end space-x-2">
            <button id="cancel-save-button" class="bg-slate-200 text-slate-700 px-4 py-2 rounded-lg hover:bg-slate-300">저장 안 함</button>
            <button id="confirm-save-button" class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">저장하기</button>
        </div>
    `;
    showModal("custom", content);

    document.getElementById('confirm-save-button').onclick = () => {
        const folderId = document.getElementById('save-folder-select').value;
        if (!folderId) {
            // "alert"는 iframe에서 작동하지 않으므로 모달로 대체
            showModal("error", "먼저 '새 폴더 만들기'로 폴더를 1개 이상 생성해야 저장할 수 있습니다.");
            setTimeout(() => showSaveModal(summaryData, url), 2000); // 2초 후 저장 모달 다시 표시
        } else {
            handleSaveNewSummary(summaryData, url, folderId);
        }
    };
    document.getElementById('cancel-save-button').onclick = () => hideModal();
}

// 범용 모달 함수
let modalTimer;
function showModal(type, message, duration = 0) {
    clearTimeout(modalTimer);
    
    let content = "";
    let autoClose = false;
    switch (type) {
        case "loading":
            content = `
                <div class="flex items-center">
                    <div class="animate-spin rounded-full h-8 w-8 border-b-2 border-blue-600 mr-3"></div>
                    <span class="text-slate-600">${message}</span>
                </div>`;
            break;
        case "error":
            content = `
                <div class="text-red-600 font-semibold mb-2">오류 발생</div>
                <p class="text-slate-600">${message}</p>
                <button id="modal-close-button" class="mt-4 bg-red-500 text-white px-4 py-2 rounded-lg float-right">닫기</button>
            `;
            break;
        case "success":
             content = `<div class="text-green-600 font-semibold">${message}</div>`;
             autoClose = true;
            break;
        case "custom":
            content = message;
            break;
    }
    
    el.modalContent.innerHTML = content;
    el.modalBackdrop.classList.remove('hidden');

    const closeButton = document.getElementById('modal-close-button');
    if (closeButton) {
        closeButton.onclick = () => hideModal();
    }

    // 'loading'이 아니고, 명시적 닫기 버튼이 없고, duration이 설정되지 않은 커스텀 모달은
    // 모달 외부를 클릭하여 닫을 수 있게 함 (선택적: 여기서는 구현 안함)

    if (duration > 0 && autoClose) { // success 타입 등 자동 닫기
        modalTimer = setTimeout(() => hideModal(), duration);
    }
}

function hideModal() {
    el.modalBackdrop.classList.add('hidden');
    el.modalContent.innerHTML = "";
    clearTimeout(modalTimer);
}

// 간단한 HTML 이스케이프
function escapeHTML(str) {
    if (!str) return "";
    return str.replace(/[&<>"']/g, function(m) {
        return {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            '"': '&quot;',
            "'": '&#39;'
        }[m];
    });
}

// JSON 유효성 검사
function isValidJson(str) {
    if (typeof str !== 'string' || str.trim() === '') return false;
    try {
        JSON.parse(str);
    } catch (e) {
        return false;
    }
    return true;
}

// 클립보드 복사 (iframe 제한 우회 시도)
function copyToClipboard(text, button) {
    try {
        const textarea = document.createElement('textarea');
        textarea.value = text;
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand('copy');
        document.body.removeChild(textarea);
        
        const originalText = button.textContent;
        button.textContent = "복사됨!";
        setTimeout(() => { button.textContent = originalText; }, 1500);
    } catch (err) {
        console.error('클립보드 복사 실패:', err);
        // "prompt"가 차단되므로 모달을 사용해야 하나, 이 경우는 간단히 콘솔 로그만 남김
        showModal("error", "클립보드 복사 실패. 브라우저가 이 기능을 차단했습니다.", 2000);
    }
}

// 앱 시작
main();