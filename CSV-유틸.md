# 📄 CSV 파서 유틸 (csv-parse 활용)

## 개요
- 별도의 CSV 파서 유틸을 만들지 않고, **node_modules**의 [`csv-parse`](https://www.npmjs.com/package/csv-parse)를 사용하여 CSV 파일을 처리합니다.
- 업로드된 CSV 파일을 **스트리밍 방식**으로 파싱하여 메모리 사용을 최소화합니다.
- DTO + `class-validator`를 사용하여 각 행을 검증합니다.

---

## 사용 라이브러리
```bash
npm install csv-parse strip-bom-stream
