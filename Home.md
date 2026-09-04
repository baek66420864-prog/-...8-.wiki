Welcome to the -...8- wiki!
# -*- coding: utf-8 -*-


def prime_candidate_hunter(p, k_max, q_limit):
    """
    소수 판별 알고리즘을 제외하고, 
    수식 p^2 + kp + q를 만족하는 후보군을 추출하는 함수
    """
    candidates = []
    
    # k의 루프 범위를 설정 (사용자 입력값 반영)
    # k_max가 매우 크므로 실제 실행 시에는 제한이 필요할 수 있습니다.
    for k in range(6, k_max + 4, 8): 
        
        # 1. p^2 + kp의 일의 자리가 7이면 q(8)와 더했을 때 5의 배수가 됨 (제외)
        if (p**2 + k*p) % 10 == 7:
            continue
            
        # q는 8, 18, 28... (일의 자리가 8인 짝수, p보다 작아야 함)
        for q in range(8, min(p, q_limit), 10):
            
            # 후보 숫자 생성
            candidate = p**2 + k*p + q
            
            # 2. 3의 배수 판정 필터
            if candidate % 3 == 0:
                continue
                
            # 3. 7의 배수 판정 필터
            if candidate % 7 == 0:
                continue
            
            # 필터를 통과한 후보 저장
            candidates.append({
                "p": p,
                "k": k,
                "q": q,
                "candidate": candidate
            })
            
            # (주의) 결과가 너무 많아질 수 있으므로 예시로 10개만 찾으면 중단하도록 설정 가능
            if len(candidates) >= 20:
                return candidates
    return candidates
# --- 실행 설정 ---
p_seed = 10000000000000407
k_range =3
q_max = 31
# 후보군 추출 (상위 10개만 예시로 추출)
results = prime_candidate_hunter(p_seed, k_max=k_range, q_limit=q_max)
print(f"--- [p={p_seed}] 기반 소수 후보 추출 ---")
if not results:
    print("조건을 만족하는 후보를 찾지 못했습니다.")
else:
    for res in results:
        print(f"공식: {res['p']}^2 + {res['k']}*{res['p']} + {res['q']} = {res['candidate']}")
