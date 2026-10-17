# Nuclear Reaction Yield

Proton beam과 $^{40}\mathrm{Ar}$ gas target에서 생성되는 중성자와 검출 계수를 계산한다. 여기서는 중성자 생성 반응을 $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$로 두고, **입사 proton당 반응 확률** $Y$, **생성률** $R_n$ [s⁻¹], **검출 계수율** $R_{\mathrm{det}}$ [counts/s]을 구분한다.

## Beam

타겟에 도달하는 proton beam의 평균 전류를 $I=1\ \mu\mathrm{A}$로 둔다. Proton의 전하는 $+e$이므로 초당 입사 입자 수는

$$
\dot N_p=\frac{I}{e}
=\frac{1.0\times10^{-6}\ \mathrm{C/s}}{1.602176634\times10^{-19}\ \mathrm{C}}
=6.2415\times10^{12}\ \mathrm{protons/s}.
$$

일정한 전류로 시간 $t$ 동안 조사하면

$$
N_p=\frac{It}{e},\qquad
N_p(1\ \mathrm{hour})=2.247\times10^{16}\ \mathrm{protons}.
$$

전류가 시간에 따라 변하면 적산 전하 $Q=\int I(t)dt$를 사용하여 $N_p=Q/e$로 계산한다. 위 전류는 타겟에 실제로 입사하는 전류이며, 상류에서 측정한 전류라면 빔 수송 손실을 반영해야 한다.

빔 에너지 $E_p$는 아직 지정하지 않았다. 반응 단면적과 타겟 내부 에너지 손실을 계산하려면 가스 입구에서의 proton 에너지가 필요하다.

## Target

| 항목 | 기준값 |
| --- | --- |
| 타겟 | 순수한 $^{40}\mathrm{Ar}$ gas |
| 압력 $P$ | 1.5 bar **절대압** = $1.5\times10^5$ Pa |
| 온도 $T$ | 100 K |
| 빔 경로 길이 $L$ | 5 mm = 0.5 cm |
| 밀도 모델 | 균일한 이상기체, $Z=1$ |

### 1. 체적 수밀도와 면밀도

Ar은 단원자 기체이므로 이상기체 식으로부터

$$
n_V=\frac{P}{k_B T}
=\frac{1.5\times10^5}{(1.380649\times10^{-23})(100)}
=1.0864\times10^{26}\ \mathrm{atoms/m^3}
=1.0864\times10^{20}\ \mathrm{atoms/cm^3}.
$$

빔 경로를 따라 적분한 타겟 면밀도는

$$
N_t=\int_0^L n_V(x)dx=n_VL
=\boxed{5.4322\times10^{19}\ \mathrm{atoms/cm^2}}.
$$

이상기체 기준으로 조건을 바꾸면

$$
N_t=5.4322\times10^{19}
\left(\frac{P}{1.5\ \mathrm{bar}}\right)
\left(\frac{100\ \mathrm{K}}{T}\right)
\left(\frac{L}{5\ \mathrm{mm}}\right)
\quad[\mathrm{atoms/cm^2}].
$$

실제 기체의 압축성 계수 $Z$를 적용하면 $n_V=P/(Zk_BT)$이다. 여기의 수치는 100 K에서의 실제 기체 보정을 포함하지 않은 초기 추정값이다. 온도 분포가 있으면 $P/[Z(x)k_BT(x)]$를 경로에 따라 적분한다. $^{40}\mathrm{Ar}$ 원자 분율이 $f_{40}<1$이면 반응에 사용할 면밀도는 $f_{40}N_t$이다.

관련 계산: [Target Number Density](Target-Number-Density), [Target Thickness](Target-Thickness).

### 2. 반응 확률과 중성자 생성률

빔 전체가 타겟을 통과하고, 빔 감쇠를 무시할 수 있으며, 타겟 내부에서 단면적 $\sigma$가 거의 일정하면

$$
Y\simeq N_t\sigma,\qquad
R_n=\dot N_pY=\frac{I}{e}N_t\sigma.
$$

여기서 $\sigma$는 $(p,n)$ 반응의 전 입체각 적분 단면적이며, 반응당 중성자 한 개를 가정한다. $1\ \mathrm{mb}=10^{-27}\ \mathrm{cm^2}$를 사용하면

$$
Y=5.4322\times10^{-8}\left(\frac{\sigma}{1\ \mathrm{mb}}\right),
$$

$$
\boxed{R_n=3.3905\times10^5\left(\frac{\sigma}{1\ \mathrm{mb}}\right)\ \mathrm{neutrons/s}}.
$$

| 가정한 단면적 | 중성자 생성률 | 1시간 생성량 |
| --- | --- | --- |
| 1 mb | $3.39\times10^5$ s⁻¹ | $1.22\times10^9$ |
| 10 mb | $3.39\times10^6$ s⁻¹ | $1.22\times10^{10}$ |
| 100 mb | $3.39\times10^7$ s⁻¹ | $1.22\times10^{11}$ |

**표의 단면적은 계산 예시이며 실제 반응 단면적을 지정한 값이 아니다.** 실제 생성률에는 빔 에너지에 맞는 $\sigma(E_p)$가 필요하다.

가스 내부 에너지 손실로 단면적이 변하면 다음 적분을 사용한다.

$$
R_n=\frac{I}{e}\int_0^L n_V(x)\sigma[E_p(x)]dx
=\frac{I}{e}N_t\langle\sigma\rangle,
\qquad
\langle\sigma\rangle=\frac{1}{N_t}\int_0^L n_V(x)\sigma[E_p(x)]dx.
$$

이 경우 위 표와 식의 $\sigma$를 $\langle\sigma\rangle$로 바꾼다. $E_p(x)$는 입사창에서의 에너지 손실을 반영한 뒤 [Target Thickness](Target-Thickness)의 stopping-power 적분으로 구한다. 특히 반응 문턱이나 공명 근처에서는 단면적을 상수로 둘 수 있는지 확인해야 한다.

## Neutron detector

### 1. 생성률에서 검출 계수율로 변환

중성자가 실험실계에서 등방적으로 방출되고 효율을 대표값으로 둘 수 있는 경우

$$
R_{\mathrm{det}}=R_n\frac{\Omega}{4\pi}\epsilon_n\mathcal T_n f_{\mathrm{live}},
\qquad
N_{\mathrm{det}}=R_{\mathrm{det}}t.
$$

| 기호 | 의미 |
| --- | --- |
| $\Omega$ | 타겟에서 바라본 검출기의 입체각 [sr] |
| $\epsilon_n$ | 검출기에 입사한 중성자에 대한 검출 효율; 에너지와 분석 cut에 의존 |
| $\mathcal T_n$ | 타겟·창·주변 물질을 통과하여 검출기에 도달하는 중성자 투과율 |
| $f_{\mathrm{live}}$ | DAQ live-time fraction |
| $t$ | 실제 측정 시간 [s] |

검출기가 타겟 크기에 비해 충분히 멀리 있고 검출기 면적도 거리 제곱보다 작으면, 투영 면적 $A\cos\alpha$와 거리 $r$로 $\Omega\simeq A\cos\alpha/r^2$를 사용한다. $\alpha$는 검출기 면의 법선과 중성자 입사 방향 사이의 각도다. 유한한 타겟과 가까운 검출기는 반응 위치별 입체각을 평균해야 한다.

현재 조건에서 위 단순 모델은

$$
\boxed{R_{\mathrm{det}}=3.3905\times10^5
\left(\frac{\langle\sigma\rangle}{1\ \mathrm{mb}}\right)
\frac{\Omega}{4\pi}\epsilon_n\mathcal T_n f_{\mathrm{live}}
\quad[\mathrm{counts/s}]}.
$$

### 2. 각분포와 에너지 의존성을 반영하는 경우

등방 방출을 가정할 수 없으면 실험실계의 미분 단면적과 검출기 응답을 적분한다.

$$
R_{\mathrm{det}}=\frac{I}{e}f_{\mathrm{live}}
\int_0^L n_V(x)dx
\int_{\Omega_{\mathrm{det}}(x)}d\Omega\int dE_n\,
\frac{d^2\sigma[E_p(x)]}{d\Omega\,dE_n}
\epsilon_n(E_n,\Omega)\mathcal T_n(E_n,x,\Omega).
$$

이는 배경 계수를 포함하지 않은 신호의 예상 계수율이다.

수치를 확정하려면 proton 입사 에너지, 해당 반응 단면적, 검출기의 거리·면적·각도, 중성자 에너지에 따른 검출 효율, DAQ live time이 추가로 필요하다.

### References

- [NIST SI constants](https://www.nist.gov/pml/special-publication-330/sp-330-section-2): $e=1.602176634\times10^{-19}$ C, $k_B=1.380649\times10^{-23}$ J/K (SI에서 정의된 정확한 값).
- [Study of the $^{40}\mathrm{Ar}(p,n)^{40}\mathrm{K}$ reaction](https://arxiv.org/abs/2001.11600): 반응 및 중성자 각분포의 실험 연구.
