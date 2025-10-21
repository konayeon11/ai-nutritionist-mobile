# AI 영양사 · 냉장고 퀘스트+ (모바일 전용)

이 저장소는 **GitHub Pages**로 곧바로 배포 가능한 모바일 전용 단일 HTML입니다.

## 로컬 미리보기
- 파일 더블클릭으로 `index.html`을 열면 됩니다. (서버 불필요)

## GitHub Pages 배포 가이드 (초간단)
1. GitHub에서 새 저장소를 만듭니다. 예: `ai-nutritionist-mobile`
2. 이 repo에 파일 업로드:
   - `index.html`
   - `.nojekyll`
3. 저장소 **Settings > Pages**로 이동
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `/ (root)` 선택 → **Save**
4. 수 분 후 Pages 주소가 생성됩니다.  
   - 형식: `https://<username>.github.io/ai-nutritionist-mobile/`
5. 스마트폰 브라우저에서 위 주소를 열어 레이아웃을 확인하세요.

> 이 페이지는 API 서버가 필요 없는 **프론트-only** 데모입니다.  
> 추후 FastAPI 등의 백엔드 연동 시 CORS 설정과 API 엔드포인트를 추가하십시오.
