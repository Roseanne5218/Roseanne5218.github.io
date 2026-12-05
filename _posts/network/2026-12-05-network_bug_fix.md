---
layout: post
title:  "레이싱 게임으로 한신대 가기 (동기화 오류 3건 개선)"
date:   2026-12-05 15:00:00 + 0900
categories:
  - network
description: >
  졸업작품 레이싱 게임에서 3건의 동기화 오류 개선 과정
---

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
동기화 오류 발생
</p>

졸업작품으로 만든 멀티플레이 레이싱 게임에서 동기화 오류 3가지가 발생하여 해결했다. 오류는 싱글플레이에서 "개인 PC 기준"으로 작성한 코드를 멀티플레이에서 사용해 발생한 것이다.

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | 레이싱 게임으로 한신대 가기 (졸업작품, 우수논문상) |
| 기간 | 2023.06.02 ~ 2023.11.03 |
| 인원 | 2명 (멀티 플레이 서버 구축·동기화 담당, UI, 타이머, 순위 판정, 아이템, 사운드, 맵, 코드 통합) - 기여도 50% |
| 기술 | Unity, C#, Photon PUN 2, DOTween |
| 게임 방식 | 실제 도로(병점역 ~ 한신대)를 재현한 맵에서 실시간으로 경주 |

<br/>

---

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
오류 1. 타이머 불일치
</p>

같은 순간에 출발했는데 플레이어마다 타이머 시작 시점이 달라 기록에 오차가 발생하였다. 서버 시간(PhotonNetwork.Time) 기준으로 모든 플레이어의 시간을 통일하는 방식으로 해결했다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
증상
</p>

- 두 플레이어가 동시에 출발해도 화면의 경과 시간이 서로 달랐다.
- PC 사양이 다르면 차이가 더 커졌다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
원인
</p>

카운트다운이 끝나면 각 PC가 본인 프레임 시간(`Time.deltaTime`)을 더해 경과 시간을 따로 계산했다. 로딩이 늦은 PC는 카운트다운도 늦게 끝나므로 타이머 시작도 늦어졌다. 기준 시각을 서로 주고받는 코드가 없었기 때문에 해당 방식으로 차이를 맞출 방법이 없었다.

```csharp
// 수정 전: 각 PC가 본인 시간으로 계산
void Update()
{
    if (isRacing)
        elapsed += Time.deltaTime;   // PC마다 시작 시점이 다름
    timerText.text = elapsed.ToString("F2");
}
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
해결
</p>

모든 클라이언트가 동일한 서버 시간(`PhotonNetwork.Time`)을 기준으로 하도록 바꿨다.

1. 방장의 클라이언트가 출발 시각을 정해 방 속성(Room Custom Properties)에 저장한다.
2. 모든 클라이언트는 이 값을 받아 `현재 서버 시간 - 출발 시각`으로 경과 시간을 계산한다.

```csharp
// 수정 후: 서버 시간 기준으로 통일
const string StartKey = "StartTime";

void SetStartTime()   // 마스터 클라이언트만 호출
{
    var props = new ExitGames.Client.Photon.Hashtable
    {
        { StartKey, PhotonNetwork.Time + 5.0 }   // 5초 카운트다운 후 출발
    };
    PhotonNetwork.CurrentRoom.SetCustomProperties(props);
}

void Update()
{
    if (!PhotonNetwork.CurrentRoom.CustomProperties.TryGetValue(StartKey, out object v))
        return;

    double elapsed = PhotonNetwork.Time - (double)v;
    if (elapsed < 0) return;                 // 아직 카운트다운 중
    timerText.text = elapsed.ToString("F2");
}
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
결과
</p>

로딩 속도와 관계없이 모든 플레이어가 같은 출발 시각을 기준으로 시간을 잰다. 카운트다운 숫자도 같은 값으로 계산되므로 출발 신호도 함께 맞춰졌다.

<br/>

---

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
오류 2. 차량 스폰 위치 오류
</p>

랜덤 위치에 차량을 생성하다 보니 두 차량이 겹치면서 맵 아래로 묻혔다. 입장 순서대로 번호를 부여하고, 번호별로 정해진 시작 지점에 생성하도록 바꿔 해결했다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
증상
</p>

- 게임이 시작되면 가끔 두 차량이 같은 자리에 겹쳐 생성됐다.
- 겹친 차량은 물리 충돌로 서로 밀어 도로를 뚫고 맵 아래로 묻혔다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
원인
</p>

각 클라이언트가 `PhotonNetwork.Instantiate`로 자기 차를 만들 때 위치를 랜덤으로 정했다. 두 PC가 서로의 위치를 모른 채 각자 랜덤 값을 뽑기 때문에 같은 자리나 아주 가까운 자리가 나올 수 있었다. 콜라이더가 겹친 상태로 생성되면 물리 엔진이 두 차량을 강하게 밀어내면서 차량이 바닥 아래로 빠지게 된다.

```csharp
// 수정 전: 각자 랜덤 위치에 생성
Vector3 pos = new Vector3(Random.Range(-5f, 5f), 1f, 0f);
PhotonNetwork.Instantiate("Car", pos, Quaternion.identity);
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
해결
</p>

맵에 시작 지점을 미리 배치하고 입장 순서로 정해진 번호에 맞는 지점에 생성했다. 번호는 모든 클라이언트가 다르게 받아 두 차량이 같은 자리를 받을 수 없다.

```csharp
// 수정 후: 입장 순서별 시작 지점에 생성
public Transform[] spawnPoints;   // 맵에 미리 배치한 시작 지점

void SpawnMyCar()
{
    // 플레이어 목록에서 내 순서(0, 1, ...)를 찾음
    int index = System.Array.IndexOf(PhotonNetwork.PlayerList, PhotonNetwork.LocalPlayer);
    Transform sp = spawnPoints[index % spawnPoints.Length];
    PhotonNetwork.Instantiate("Car", sp.position, sp.rotation);
}
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
결과
</p>

차량이 항상 정해진 시작 지점에 나란히 생성되어 겹침과 맵 아래로 묻히는 현상이 사라졌다. 또한 출발선이 고정되어 두 플레이어가 같은 조건에서 출발할 수 있었다.

<br/>

---

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
오류 3. 아이템 효과 공유
</p>

한 명이 부스트 아이템을 먹었는데 다른 플레이어 차량도 빨라지는 오류가 발생했다. 소유권(`photonView.IsMine`)을 확인하고, 태그 검색 대신 자기 차량에만 효과를 적용해 해결했다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
증상
</p>

- 상대가 아이템을 먹었는데 내 차가 빨라졌다.
- 반대로 내가 먹었는데 내 차에는 효과가 없는 경우도 있었다.

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
원인
</p>

해당 오류에는 두 가지 문제가 겹쳐 있었다.

1. 소유권을 확인하지 않았다. 두 차량이 같은 스크립트를 쓰기 때문에, 아이템 충돌 이벤트가 내 화면에 있는 상대 차량(복제본)에서도 실행됐다.
2. 태그로 대상을 찾았다. 효과를 줄 차량을 `FindWithTag("Player")`로 찾았는데, 두 차량의 태그가 같아서 먼저 찾은 차량에 효과가 들어갔다. 효과가 들어간 차량이 아이템을 먹은 차일 때도 아닐 때도 있었다.

```csharp
// 수정 전: 누가 먹었는지 확인하지 않고, 태그로 대상을 찾음
void OnTriggerExit(Collider other)
{
    if (other.CompareTag("item"))
        StartCoroutine(Fast());
}

IEnumerator Fast()
{
    var car = GameObject.FindWithTag("Player").GetComponent<CarController>();
    car.num = true;                      // 부스트 ON (최고 속도 증가)
    yield return new WaitForSeconds(3f);
    car.num = false;
}
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
해결
</p>

1. 충돌 이벤트에서 `photonView.IsMine`으로 내 차량일 때만 아이템을 사용한다.
2. 효과 대상은 태그 검색 대신 `GetComponent`로 이 스크립트가 붙은 자기 차량을 직접 가져온다.

```csharp
// 수정 후: 내 차량일 때만, 자기 차량에만 적용
void OnTriggerExit(Collider other)
{
    if (other.CompareTag("item") && photonView.IsMine)
    {
        GetComponent<AudioSource>().Play();
        StartCoroutine(Fast());
    }
}

IEnumerator Fast()
{
    var car = GetComponent<CarController>();   // 자기 차량
    car.num = true;
    yield return new WaitForSeconds(3f);
    car.num = false;
}
```

<p style = "color:#ed9ece; font-size:20px; font-weight:bold">
결과
</p>

아이템을 먹은 플레이어의 차량에만 3초 부스트가 적용되었다. 내 차의 속도는 내 PC가 정하고, 상대 화면에는 위치 동기화로 전달되므로 효과가 다른 차량에 적용되지 않는다.

<br/>

---

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
정리 및 배운 점
</p>

세 오류의 공통 원인은 "각 PC가 자기 기준으로 판단한 것"이고, 해결책은 "모두가 같은 기준을 보게 하거나, 누가 판단할지 정하는 것"이었다.

| 오류 | 원인 | 해결 |
| --- | --- | --- |
| 타이머 불일치 | PC마다 로컬 시간으로 계산 | 서버 시간(PhotonNetwork.Time) 기준 출발 시각 공유 |
| 차량 스폰 위치 오류 | PC마다 랜덤 위치를 따로 뽑음 | 입장 순서별 고정 시작 지점에 생성 |
| 아이템 효과 공유 | 소유권 미확인, 태그로 대상 검색 | IsMine 확인 후 자기 차량에만 적용 |

<p style = "color:#8f7cee; font-size:25px; font-weight:bold">
배운 점
</p>

- 멀티플레이에서는 기준이 하나여야 한다는 것을 알았다. 시간은 서버 시간, 위치는 공유된 플레이어 목록처럼 모든 클라이언트가 같은 값을 보는 것을 기준으로 정해야 한다.
- 같은 스크립트가 내 화면에 여러 개 있다는 것을 기억해야 한다. 내 화면의 상대 차량도 같은 코드를 실행하므로, 상태를 바꾸는 코드는 항상 IsMine으로 주인을 확인해야 한다.
- 싱글에서 잘 되던 코드도 멀티에서는 다시 검증해야 한다. 세 오류 모두 혼자 테스트할 때는 보이지 않았고, 두 PC로 동시에 접속해야 나타났다.
