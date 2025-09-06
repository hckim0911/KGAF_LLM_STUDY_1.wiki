## 📄 이슈 _내용_

### **A. DB구조 변경 요청**

### **B. 버그 수정 요청( 코드 검색  ,이미지 검색)**

**1.  현재 코드에서 검색을 하면 항상 동일한 그리고 1개만 답변이 오고 있습니다.**

**2.  텍스트 검색은 잘 유사도에 따라서 나오는데, 이미지 검색은 유사도랑 관련 없이 검색되는 것 같아서 확인해보니, 저장된 이미지랑 설명이 매칭이 안되는 것 같습니다!**


## 📝 상세 내용

### **A. DB구조 변경 요청**

1. DB 구조의 변경이 필요합니다. 영상 스크린 샷 이미지 - 해당 프레임에서의 챗팅 : 이렇게 2개의 데이터가 모두 저장되어야 합니다.
2. 따라서 추가적으로 필요한 api
	a. 영상 업로드시, 새로운 영상 정보 저장(추후 이미지 및 채팅 저장을 위한)
	b. 이미지(영상 프레임) 저장 시
	c. 채팅 저장

추가적으로 현재 /search 에서 검색이 form-data로 받도록 되어 있는것으로 보입니다. 사용자가 직접 입력창에서 검색하는 경우에는 부합하나, 저희가 하는 시스템에서 검색할때는 form-data는 아닌 것 같아서 JSON body 등으로 수정하는 것은 어떤지 제안드립니다. (물론 작동에는 영향이 없기에 우선순위는 아니지만요)


### **B. 버그 수정 요청( 코드 검색  ,이미지 검색)**


_1.  현재 코드에서 검색을 하면 항상 동일한 그리고 1개만 답변이 오고 있습니다. 원인은 다음과 같습니다.__

```
----------------------------------
lib/python3.12/site-packages/torch/nn/modules/module.py:1762: FutureWarning: `encoder_attention_mask` is deprecated and will be removed in version 4.55.0 for `BertSdpaSelfAttention.forward`.
  return forward_call(*args, **kwargs)
Batches: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00,  9.24it/s]
INFO:src.utils.data_ingestion:Ingested multimodal document with ID: None
Batches: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 1/1 [00:00<00:00, 32.91it/s]
ERROR:__main__:문서 수집 실패 (food_002): E11000 duplicate key error collection: multimodal_rag.multimodal_documents index: _id_ dup key: { _id: null }, full error: {'index': 0, : 11000, 'errmsg': 'E11000 duplicate key error collection: multimodal_rag.multimodal_documents index: _id_ dup key: { _id: null }', 'keyPattern': {'_id': 1}, 'keyValue': {'_id': None}}
Batches: 100%|
----------------------------------
```

<img width="1610" height="1310" alt="Image" src="https://github.com/user-attachments/assets/b02790a6-c6f5-4d07-b744-5ca9af3113d5" />

demo.py 에서 이미지 파일을 가지고 db 생성을 하고 있습니다. 다만 data_ingestion.py 의 ingest_multimodal 함수에서 Document를 생성하고 있는데 _id 가 설정되어 있지 않아서 모두 id가 None입니다. 이에, 첫번째 이미지는 id가 None으로 되지만, 기존에 id가 None인게 없으니 추가가 되지만, 그 후 이미지 부터는 id가 겹처서 추가가 되지 않습니다.

해결책으로는
a. 이미지의 id를 받아온다
b. 그냥 랜덤 id를 부여한다.  _id=str(uuid.uuid4())

_id=str(uuid.uuid4()) 로 수정하면 정상 작동하는 것 확인했습니다.




_2.  텍스트 검색은 잘 유사도에 따라서 나오는데, 이미지 검색은 유사도랑 관련 없이 검색되는 것 같아서 확인해보니, 저장된 이미지랑 설명이 매칭이 안되는 것 같습니다!__
```

<img width="1966" height="1594" alt="Image" src="https://github.com/user-attachments/assets/d6e2a9fe-132a-4b1d-8dbf-86b3b12ce984" />

{
    "id": "animals_001",
    "text": "A beautiful photo featuring lion",
    "image_path": "/Users/jaehyeon/Developer/llm_study/multimodal-mongodb-retrieval-system/data/images/animals_001.jpg",
    "category": "animals",
    "keyword": "lion",
    "metadata": {
      "category": "animals",
      "keyword": "lion",
      "source": "picsum",
      "image_id": 768,
      "width": 800,
      "height": 600
    }
  }

```

## ✅ 체크리스트
- [ ] 프레임-채팅 저장 구조로 DB 개편
- [ ] /search에서 form-data → JSON body 수정
- [ ] id=None 문제 해결
- [ ] 이미지 검색 매치 버그 수정

## 📍 레퍼런스

