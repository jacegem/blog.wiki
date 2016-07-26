
# Chapter 1. 소개
## 1.1 개요
GeoServer 는 Java 로 개발되어 지리공간(geospatial) 데이터를 공유·편집할 수 있는 오픈 소스 GIS 소프트웨어 서버입니다. 호환성(interoperability)을 전제로 설계되었기 때문에, 개방형 표준을 따르는 다양한 공간 데이터 소스를 생산할 수 있습니다.

# Chapter 2. 설치

## 2.4 Web archive (WAR)

# Chapter 4. GeoServer 데이터 디렉토리

## 4.2 데이터 디렉토리 설정

### 4.2.4 Web Archive

#### 4.2.4.1 Servlet context parameter

```xml
<web-app>
...
  <context-param>
    <param-name>GEOSERVER_DATA_DIR</param-name>
    <param-value>/var/lib/geoserver_data</param-value>
  </context-param>
...
</web-app>
```

## 4.3 데이터 디렉토리의 구조

### 4.3.1 The .xml files

파일 | 설명
---|---
global.xml | 모든 서비스에 공통적인 연락처 정보, JAI 설정, 캐릭터셋, 세부 정보 수준(verbosity) 등의 설정 정보를 담고 있습니다.
logging.xml | 로그 수준, 로그 파일 위치, 로그를 표준 출력(stdout)할지 여부 등 로그 파라미터를 설정합니다.
wcs.xml | WCS 서비스를 위한 서비스 메타데이터 및 여러 설정 정보를 담고 있습니다.
wfs.xml | WFS 서비스를 위한 서비스 메타데이터 및 여러 설정 정보를 담고 있습니다.
wms.xml | WMS 서비스를 위한 서비스 메타데이터 및 여러 설정 정보를 담고 있습니다.

### 4.3.5 geosearch
`geosearch` 디렉토리는 KML 파일의 출력 범위 기준(regionation)에 대한 정보를 담고 있습니다. 

### 4.3.6 gwc
`gwc` 디렉토리는 GeoWebCache 서비스가 생성한 캐시(cache)를 보관합니다.

### 4.3.7 layergroups
`layergroups` 디렉토리는 정의도니 레이어 그룹(layergroup)에 대한 설정 정보를 담고 있습니다.

### 4.3.8 logs
`logs` 디렉토리는 로그 프로파일(logging profiles)과 기본 `geoserver.log` 로그 파일에 대한 설정 정보를 담고 있습니다.

### 4.3.9 palettes
`palettes` 디렉토리는 미리 계산된(pre-computed) 이미지 팔레트(Image Palettes)를 저장하는데 사용됩니다. GeoServer WMS 가 생산된 이미지의 질을 유지하면서도 용량을 줄이기 위한 한 방편으로 이미지 팔레트를 사용합니다. 

### 4.3.10 security
`security` 디렉토리는 GeoServer의 보안 서브시스템을 설정하는 데 사용되는 파일들을 담고 있습니다. 접속 역할(access roles)을 정의하는 일련의 속성(property) 파일도 포함되는데, 이 속성 파일은 각 역할이 접속할 수 있도록 인증받은 서비스 및 데이터도 함께 정의하고 있습니다.

### 4.3.11 styles
`styles` 디렉토리는 GeoServer WMS 가 사용하는 스타일 정보를 담은  Styled Layer Description(SLD) 파일을 담고 있습니다. 이 디렉토리 안의 catalog.xml 파일 내부에는 각각 다음과 같은 값이 존재합니다. 
```xml
<style id="point_style" file="default_point.sld"/>
```

### 4.3.12 templates
`templates` 디렉토리는 GeoServer 의 templating 서브시스템이 사용하는 파일을 담고 있습니다. 템플릿은 다양한 GeoServer 작업의 산출물을 사용자정의하는 데 사용됩니다.

### 4.3.13 user_projections
`user_projections` 디렉토리는 사용자정의 공간 참조 시스템(custom spatial reference systems)을 정의하는 데 사용되는 epsg.properties 파일을 담고 있습니다. 이 파일은 공식 EPSG 데이터베이스의 일부가 아닙니다.

### 4.3.14 www
`www` 디렉토리는 GeoServer 가 일반적인 웹 서버처럼 파일들을 서비스할 수 있도록 해줍니다. 이 디렉토리의 내용물은 `http://<host:port>/geoserver/www` 주소에서 서비스됩니다. 정식 웹 서버를 대체할 만큼은 아니지만, 클라이언트 중심(client-side) 매핑 응용 프로그램을 서비스하는 데 유용합니다. 


# Chapter 5. 웹 관리 인터페이스

## 5.2 서버

#### 5.2.1.1 Status 필드 설명

옵션 | 설명
---|---
Locks | WFS 에 한번에 한 명만 피처를 업데이트할 수 있도록 피처를 잠그는 기능이 있습니다. 데이터가 잠겨져 있을 때에는 단 한 명의 WFS 편집자만 편집이 가능합니다. 편집된 데이터가 게시(post)됐을 때 잠금이 풀려 다른 WFS 편집자들이 피처를 편집할 수 있게 됩니다. locks 값이 0 이라는 것은 모든 잠금이 풀렷다는 의미입니다. locks 값이 0이 아니라면, "free locks" 버튼을 클릭해서 현재 서버가 서비스하고 있는 모든 피처의 잠금을 풀고, locks 값을 0으로 만들어 주십시오
Connections | 백터 저장소(vector stores) 참조 개수 위의 경우에는 접속 가능한 수는 4입니다. 
Memory Usage | GeoServer 가 현재 사용하고 있는 메모리 용량입니다. 


### 5.2.5 JAI
Java Advanced Imaging(JAI)는 Sun Microsystems 가 개발하고 오픈소스 라이선스에 따라 배포하느 이미지 조정(manipulation) 라이브러리입니다. JAI Image I/O Tools 는 표준 Java Image I/O Framework 을 위한 읽기 도구(reader), 쓰기 도구(writer), 스트리밍 플러그인(stream plug-in)을 제공합니다. WMS 및 WCS 실행 시 모두 사용하는 몇몇 JAI 파라미터들을 JAI Settings 페이지에서 설정할 수 있습니다.

#### 5.2.5.1 메모리와 타일링
대용량 이미지를 서비스할 때 이미지 전체를 메모리에 로드하기보다 이미지 서브셋(subsets)으로 작업하는 편이 효율적입니다. 원본 이미지를 모자이크처럼 쪼개서(tessellation) 전체 이미지 데이터를 한꺼번에 읽기보다 조금씩 일어들이는 타일링 기법이 널리 쓰입니다. 하나의 타일(tile)을 처리할 경우 주변 타일도 함께 처리해야 하는 경우가 대부분이기 때문에, 타일링 기법을 타일 캐싱(tile-caching) 매커니즘과 함께 사용해야 합니다. 다음 JAI 파라미터 설정을 통해 작업 효율을 최적화하기 위한 JAI 캐시 메커니즘을 관리할 수 있습니다.

Memory Capcity - 타일에 메모리를 할당하기 위해 JAI 에서 TileCache 라는 인터페이스를 제공하고 있습니다. Memory Capacity 는 공통 JAI TileCache 를 사용 가능한 메모리 총량의 백분율값으로 설정합니다. 0 에서 1 사이의 값이어야 합니다. 새 Memory Capacity 값이 현재 Memory Capacity 보다 작을 경우 원하는 설정에 맞추기 위해 캐시가 담고 있던 타일들을 지웁니다. 타일 캐시에 대용량 메모리를 설정하면, 쌍방향(interactive) 작업은 빨라지지만 타일 캐시는 금방 가득 차게 됩니다. 타일 캐시에 적은 용량의 메모리를 설정하면, 작업 효율이 나빠집니다.



#### 5.3.1.1 이미지 아웃풋

WMS 의 래스터, 백터, 커버리지 데이터에 대한 GetMap 요청에 따라 모든 이미지 산출물을 생산할 수 있습니다. WMS 는 공간 데이터가 담고 있는 피처 데이터에 대한 접근을 허용하지 않으면서도 공간 데이터를 시각적으로 표출할 수 있는 방법입니다.

포맷 | 설명
---|---
KML | KML(Keyhole Markup Language)은 구끌어스 또는 구글맵 같은 어스브라우저(EarthBrowser)에서 지리 데이터를 표출하기 위한 XML 기반 언어 스키마(schema)입니다. KML은 요소 및 속성을 포함하는 태그(tag) 기반 구조를 사용합니다. GeoServer에서 KML 파일을 KMZ 이라는 파일 확장명으로 배포되는데, KML 을 압축한 파일이라는 의미입니다.
JPEG | WMS 의 래스터 포맷 산출물입니다. JPEG 은 압축 그래픽 파일 포맷으로, 압축 시 약간 질이 손상됩니다. 사진에 사용하기에는 최적이지만 데이터를 정확하게 복제하는 데에는 추천하지 않습니다. 


#### 5.3.1.2 텍스트 아웃풋
포맷 | 설명
---|---
AtomPub | XLM 포맷 형식의 WMS 공간 데이터 산출물입니다. AtomPub(Atom Publishing Protocol) 은 HTTP 와 XML 을 사용해서 웹 리소스를 생산하고 편집하는 데 쓰이는 응용 프로그램 레벨의 프로토콜입니다. 컨텐츠 수집·배포자(content Ssyndication)를 위한 RSS 표준을 대신하기 위해 만들어진 Atom 은 지리 데이터를 구독(subscription) 할 수 있게 해줍니다. 



---
## 참고
- http://www.osgeo.kr/149