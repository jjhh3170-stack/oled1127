# OLED 실험 10주차 결과보고서: ADPL (Angular Dependent Photoluminescence)

이영빈 / 2023101942

## Ⅰ. 실험 목적

유기 박막 내 발광 분자의 transition dipole moment(TDM) 배향을 ADPL로 측정하고, 배향이 OLED의 광추출 효율과 EQE에 미치는 영향을 확인한다.

## Ⅱ. 실험 원리

### A. ADPL과 편광 모드

박막 내 쌍극자의 방사는 TE(s-pol)와 TM(p-pol) 성분으로 나뉜다. 수평 쌍극자(p<sub>x</sub>, p<sub>y</sub>)는 TE와 TM에 모두 기여하고, 수직 쌍극자(p<sub>z</sub>)는 TM에만 기여한다. 수직 쌍극자의 TM 방사는 sin<sup>2</sup>θ에 비례하므로 0°에서는 0이고 고각에서 커진다. 따라서 p-pol 각도별 세기를 측정해 시뮬레이션과 fitting하면 수평 : 수직 쌍극자 비율을 구할 수 있다.

### B. 직접광, 반사광과 임계각

발광층에서 기판 쪽으로 바로 나가는 직접광과 박막 윗면(유기층/공기 계면)에서 반사되어 기판 쪽으로 오는 반사광이 간섭한다. Quartz 내부 각도 θ가 임계각 θ<sub>c</sub>보다 커지면 윗면에서 전반사가 일어나며, θ<sub>c</sub> 부근에서 반사계수의 크기와 위상이 급격히 바뀌어 간섭 조건이 달라진다.

> sin θ<sub>c</sub> = n<sub>air</sub> / n<sub>quartz</sub> = 1 / 1.46,  θ<sub>c</sub> ≈ 43°

## Ⅲ. 실험 방법

### A. 기구 및 재료

Quartz, ADPL 측정 장비, Ellipsometer, Thermal Evaporator, TCTA, Bepp<sub>2</sub>, Ir(ppy)<sub>2</sub>(acac), Index matching gel, Carbon tape

### B. 실험 과정

1. Quartz 위에 TCTA : Ir(ppy)<sub>2</sub>(acac)와 Bepp<sub>2</sub> : Ir(ppy)<sub>2</sub>(acac)를 각각 공증착하고 encapsulation한다.
2. ADPL jig에 carbon tape를 붙이고, glass에 index matching gel을 발라 시료를 장착한다.
3. P-pol로 설정하고 single shot으로 photon count를 1.5 ~ 2만으로 맞춘 뒤 start를 눌러 각도별 PL을 측정한다.
4. Analysis에 시료 구조를 입력하고 측정값을 시뮬레이션과 fitting해 배향 비율을 구한다.

## Ⅳ. 결과 및 고찰

### 1. Orientation order parameter (S)에 대해 설명하시오.

S는 발광 분자 TDM이 기판 법선(z축)에 대해 이루는 각 θ의 분포를 하나의 값으로 나타낸 지표이다.

> S = (3⟨cos<sup>2</sup>θ⟩ − 1) / 2

⟨cos<sup>2</sup>θ⟩는 전체 쌍극자 중 수직 성분의 비율 Θ와 같으므로 S = (3Θ − 1)/2로도 쓴다. S는 −0.5에서 1 사이의 값을 가지며, 음수일수록 수평 배향, 양수일수록 수직 배향이 우세하다. ADPL fitting으로 얻은 수평 : 수직 비율로부터 S를 바로 계산할 수 있다. Ellipsometry(VASE)에서는 막의 수평 방향 extinction coefficient k<sub>o</sub>와 수직 방향 k<sub>e</sub>의 흡수 peak 값으로 같은 S를 구한다.

> S = (k<sub>e</sub> − k<sub>o</sub>) / (k<sub>e</sub> + 2k<sub>o</sub>)

### 2. S = 1, 0, −0.5가 의미하는 바가 무엇인지 설명하시오.

- **S = 1**: ⟨cos<sup>2</sup>θ⟩ = 1. 모든 TDM이 기판에 수직(θ = 0°)이다. 빛이 주로 기판 면 방향으로 방사되어 대부분 WG/SPP 모드로 손실된다.
- **S = 0**: ⟨cos<sup>2</sup>θ⟩ = 1/3. 배향이 무작위인 isotropic 상태이며 수평 : 수직 = 67 : 33이다.
- **S = −0.5**: ⟨cos<sup>2</sup>θ⟩ = 0. 모든 TDM이 기판에 평행(θ = 90°)한 완전 수평 배향이며 수평 : 수직 = 100 : 0이다. 정면 방향 방사가 가장 크다.

![](figures/fig_s_orient.png)

**Fig. 1** S 값에 따른 TDM 배향 (화살표: TDM 방향, θ: 기판 법선과 이루는 각)

### 3. EML층의 수직/수평 배향에 따른 OLED 소자 EQE 변화에 대해 설명하시오.

> EQE = γ × η<sub>S/T</sub> × Φ<sub>PL</sub> × η<sub>out</sub>

배향은 이 중 광추출 효율 η<sub>out</sub>을 바꾼다. 쌍극자는 축 방향으로는 방사하지 않고 축에 수직한 방향으로 가장 강하게 방사한다. 수평 쌍극자는 기판 법선 방향, 즉 escape cone 안쪽으로 빛을 많이 내보내므로 air mode 비율이 높다. 수직 쌍극자는 기판과 평행한 고각 방향으로 방사하며, 이 빛은 전반사 조건을 만족해 waveguide mode에 갇히고 금속 전극 근처에서는 SPP와 강하게 결합한다.

따라서 수평 배향이 커질수록 η<sub>out</sub>과 EQE가 증가한다. 일반적인 bottom emission 소자에서 isotropic(S = 0)일 때 η<sub>out</sub>은 약 20 %이고, 완전 수평(S = −0.5)이면 약 30 %로 1.5배 가까이 증가한다. 반대로 수직 배향이 커지면 SPP 손실이 늘어 EQE가 감소한다.

### 4. 측정결과 (TCTA : Ir(ppy)<sub>2</sub>(acac) / Bepp<sub>2</sub> : Ir(ppy)<sub>2</sub>(acac)) 배향 변화를 설명하고 이에 따른 소자의 효율 변화를 예상하여 설명하시오.

![](figures/fig1_tcta.png)

**Fig. 2** TCTA : Ir(ppy)<sub>2</sub>(acac)의 p-pol ADPL (519 nm)

![](figures/fig2_bepp2.png)

**Fig. 3** Bepp<sub>2</sub> : Ir(ppy)<sub>2</sub>(acac)의 p-pol ADPL (523 nm)

**Table 1** ADPL fitting 결과

| 항목 | TCTA : Ir(ppy)<sub>2</sub>(acac) | Bepp<sub>2</sub> : Ir(ppy)<sub>2</sub>(acac) |
|---|---|---|
| PL peak | 519 nm | 523 nm |
| 수평 : 수직 | 67.5 : 32.5 | 72.6 : 27.4 |
| Θ (수직 비율) | 0.325 | 0.274 |
| S | −0.013 | −0.089 |
| 극소점 (각도, 세기) | 42°, 0.49 | 42°, 0.44 |
| 극대점 (각도, 세기) | 54°, 1.03 | 55°, 0.93 |
| 예상 η<sub>out</sub> | 약 20 % | 약 22 % |

S는 Table 1의 비율을 S = (3Θ − 1)/2에 대입해 구했다. 예: Bepp<sub>2</sub>는 (3 × 0.274 − 1)/2 = −0.089이다.

두 시료 모두 0 ~ 20°에서는 측정값과 세 계산 곡선이 거의 겹친다. 이 구간의 p-pol 세기는 주로 수평 쌍극자가 결정하고, 수직 쌍극자의 기여(∝ sin<sup>2</sup>θ)가 작기 때문이다. 각도가 커지면 완전 수평 곡선이 먼저 아래로 벌어지고, 두 시료의 차이는 45° 이후 극대점에서 뚜렷해진다. 완전 수평 곡선의 극대값은 0.57이고 isotropic 곡선은 1.05인데, TCTA는 1.03으로 isotropic 곡선과 거의 겹치고 Bepp<sub>2</sub>는 0.93으로 두 곡선 사이에 있다. 고각 극대는 수직 쌍극자의 TM 방사이므로, 이 값이 낮은 Bepp<sub>2</sub>가 수직 성분이 적고 수평 배향이 더 강하다. TCTA에서는 Ir(ppy)<sub>2</sub>(acac)가 거의 무작위로 배향된다.

42 ~ 44° 부근의 극소점은 quartz/공기 임계각(약 43°) 부근에서 직접광과 반사광의 간섭 조건이 급변해 생긴다. 완전 수평 곡선은 이 각도에서 0.05까지 떨어지는데, 수평 쌍극자의 p-pol 직접광과 반사광이 거의 상쇄되기 때문이다. 수직 쌍극자는 방사 패턴이 달라 이 각도에서도 세기가 남으므로, 수직 성분이 많을수록 극소점이 얕아진다. 실제로 극소값은 TCTA 0.49, Bepp<sub>2</sub> 0.44로 TCTA가 더 얕아 고각 극대값과 같은 결론을 준다.

같은 dopant인데 배향이 다른 것은 증착 중 박막 표면에서 Ir(ppy)<sub>2</sub>(acac)와 host 분자 사이의 상호작용이 달라, ppy 리간드가 기판에 눕는 정렬 정도가 host에 따라 달라지기 때문이다. PL peak가 4 nm 다른 것은 host 극성 차이에 따른 작은 spectral shift로, 배향 해석에는 영향이 작다.

효율은 다른 요소(γ, η<sub>S/T</sub>, Φ<sub>PL</sub>)가 같다고 가정하고 η<sub>out</sub>이 isotropic 20 %와 완전 수평 30 % 사이에서 Θ에 따라 선형으로 변한다고 보고 추정했다.

> η<sub>out</sub> ≈ 30 % − 10 % × 3Θ

> TCTA: 30 − 10 × 0.975 ≈ 20.3 %,  Bepp<sub>2</sub>: 30 − 10 × 0.822 ≈ 21.8 %

따라서 Bepp<sub>2</sub> host 소자의 EQE가 TCTA host 소자보다 약 1.08배 높을 것으로 예상한다. 다만 TCTA는 정공 수송성, Bepp<sub>2</sub>는 전자 수송성 host여서 실제 소자에서는 전하 균형(γ) 차이도 EQE에 함께 영향을 준다.

## 참고문헌

1. W. Brütting, J. Frischeisen, T. D. Schmidt, B. J. Scholz, C. Mayr, "Device efficiency of organic light-emitting diodes: Progress by improved light outcoupling," Phys. Status Solidi A 210, 44 (2013).
2. D. Yokoyama, "Molecular orientation in small-molecule organic light-emitting diodes," J. Mater. Chem. 21, 19187 (2011).
3. C.-K. Moon, K.-H. Kim, J.-J. Kim, "Unraveling the orientation of phosphors doped in organic semiconducting layers," Nat. Commun. 8, 791 (2017).
