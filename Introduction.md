## Purpose 
본 프로젝트의 목표는 웹에서 차트를 구현하기 위해 제공되는 `billboard.js` 오픈소스 라이브러리의 기능을 확장하여 신규 릴리즈 단계까지 진행하는 것이다. 구체적으로 우리는 프로젝트에서 (1) 현재 라이브러리가 지원하지 않는 차트를 구현하여 라이브러리에 추가하고, (2) 구현한 내용을 실제 코드에 merge하여 신규 릴리즈 단계까지 진행시키고자 한다.

## Problem Statement (SOW, Statement Of Work)
[`billboard.js`](https://naver.github.io/billboard.js/) 는 데이터 시각화 업무에서 사용되는 다양한 종류의 차트를 웹에서 쉽고 간단하게 구현하기 위해 개발된 오픈소스 라이브러리이다. 차트는 데이터를 시각화할 때 사용되는 도구이다. 예를 들어, [인구 성장률을 보여주는 데이터를 시각화](https://kosis.kr/visual/populationKorea/PopulationByNumber/PopulationByNumberMain.do)할 때는 line chart를 사용하면 데이터를 효과적으로 보여줄 수 있다 . 데이터의 특징 및 상황에 따라 다양한 종류의 차트가 사용된다. 예를 들어, [특정 제품의 시장 점유율을 보여주는 데이터를 시각화](https://www.mekkographics.com/portfolio-item/smartphone-market-share/)할 때는 앞서 사용한 line chart로는 그 의미를 전달하기에 적절하지 않기에 pie chart가 고려된다. 이런 이유로 데이터를 시각화하는 업무에서는 상황에 따라 다양한 종류의 차트를 사용할 수 있는 환경이 요구된다. `billboard.js`는 이런 데이터 시각과 업무의 요구를 만족시키기 위해 개발된 라이브러리이다.
하지만 현재 `billboard.js`에는 아직 지원되지 않는 차트 유형들이 존재한다. 여러 차트 유형들 중에서  polar chart가 아직 지원되지 않는다. Polar chart는 주로 특정 측정 목표에 대한 평가 항목이 여러 개일 때 항목 수에 따라 원을 같은 간격으로 나누고 각 항목에 대한 평가 결과를 각 부분에 표시하여 항목간 균형을 확인할 때 사용되는 차트이다. 가령, [특정 나라의 삶의 질에 대한 평가 항목(예: 공기, 교육 수준, 수입 등)이 여러 개이고, 평가 항목 간의 균형을 한눈에 비교하고자 할때](http://www.datavisualisation-r.com/polar-area-charts-with-labels-panel/) polar chart를 사용하면 효과적으로 데이터를 시각화하는 것이 가능하다. 

이에 본 프로젝트에서는 `billboard.js` 내부에 앞서 파악한 현재 지원되지 않는 차트인  polar chart를 구현하여 추가하고자 한다. 본 차트 유형은 실생활에서 데이터를 시각화할때 자주 고려되는 유형들이기에 라이브러리가 본 차트가 지원하게되면 이전보다 넓은 범위의 데이터 시각화 요구를 만족할 수 있게 될 것으로 기대된다.
