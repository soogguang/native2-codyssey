## 제목

eval_recommend.py에 연속 한도 초과 중단 추가

## 요약

`recommendation-server/scripts/eval_recommend.py`에서 Gemini 한도 초과(`AI_RATE_LIMIT`)가 연속으로 발생할 때 한도 낭비를 줄이기 위해 실행을 중단하는 기능을 추가했습니다. 또한 일부 결과가 비거나 3회 실행이 채워지지 않은 경우 집계 값이 왜곡되지 않도록 `None` 처리 및 요약 Markdown 출력을 보완했습니다.

## 이전 작업 대비 변경점

* `--stop-after`(기본값 `3`) CLI 옵션을 추가하고, `code == "AI_RATE_LIMIT"`가 연속으로 `args.stop_after` 횟수에 도달하면 `Stop` 예외를 발생시켜 실험을 중단하도록 변경했습니다.


* 중단 시 `stopped = True`로 설정하고 안내 메시지를 출력하며, `req_rows`가 비어 있으면 `sys.exit("저장할 결과가 없어요.")`로 종료하고 `_save`에 `stopped` 인자를 전달하도록 수정했습니다.


* `experiments`에서 `pref_rows`, `rep_rows`를 `main`에서 초기화해 넘기도록 변경하고, 선호 반영 비교(`rank_changed`, `p_score_up`)는 양쪽 결과가 모두 있을 때만 계산하며 일관성 비교(`same_top1`, `common_titles`)는 `len(ok) == 3`일 때만 계산하고 그 외에는 `None`을 할당하도록 수정했습니다.


* `_save`에서 생성되는 요약 Markdown에 `stopped` 여부에 따른 중단 안내 문구를 추가하고, 요청 수 표기(`계획: ...`), `main_req`가 비었을 때 응답 시간 `-` 처리, 지표가 `None`일 때 `-` 출력을 반영했습니다.



## 테스트 방법

* 확인 필요

## 리뷰 포인트

* `AI_RATE_LIMIT` 연속 횟수(`streak["n"]`)가 `Stop` 발생 후 다음 요청으로 넘어가지 않고 `experiments` 루프를 즉시 빠져나와 중간 결과(`_save`)가 의도대로 저장되는지 확인해 주세요.


* 반복 실험(`REPEAT_MEALS`)에서 3회 중 일부만 성공했을 때 `same_top1`과 `common_titles`가 `None`으로 처리되고 요약 Markdown에 `-`로 표시되는 흐름이 적절한지 확인해 주세요.


* `main_req`가 비어 있을 때 `ok[0]['source'] if ok else '-'` 등 다른 요약 항목에서도 빈 리스트 접근이나 집계 오류가 없는지 확인해 주세요.