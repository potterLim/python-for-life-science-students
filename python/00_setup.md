# 00. 실행 환경 준비하기

코드를 입력하고 실행하려면 먼저 내 컴퓨터에 Python을 설치하고, 코드를 적을 편집기와 코드를 실행할 터미널을 준비해야 합니다.

이 문서는 한 번만 따라 하면 됩니다. 여기서 준비한 환경은 이후의 Python 빠른 준비 문서와 모든 프로젝트에서 그대로 사용합니다.

처음이라면 30분에서 1시간 정도 걸립니다. 설치 파일과 라이브러리를 내려받아야 하므로 인터넷에 연결된 상태에서 진행합니다.

준비할 것은 다섯 가지입니다.

1. Python 설치하기
2. 이 저장소 내려받기
3. 편집기 준비하기
4. 첫 번째 `.py` 파일 실행하기
5. 라이브러리 설치하기

Windows와 macOS는 설치 방법이 조금 다릅니다. 운영체제별로 나뉜 부분은 내 운영체제에 해당하는 부분만 따라 하면 됩니다.

## 1. Python 설치하기

이 문서는 Python 3.14를 기준으로 설명합니다. 이 저장소의 코드는 Python 3.11에서 실행해 확인했고, 3.13과 3.14에서도 필요한 라이브러리가 모두 설치되는 것을 확인했습니다.

python.org에는 3.14보다 새로운 버전이 먼저 보일 수 있습니다. 가장 최근에 나온 버전에서는 일부 라이브러리가 아직 설치되지 않을 수 있으므로 처음에는 3.14를 설치하는 편이 안전합니다. 이미 Python 3.11 이상이 설치되어 있다면 새로 설치하지 않고 그대로 사용해도 됩니다.

### Windows

Windows에서는 python.org가 권장하는 `Python install manager`로 설치합니다. 이 프로그램을 먼저 설치한 뒤, 이 프로그램으로 원하는 버전의 Python을 설치하는 방식입니다.

1. [python.org의 Windows 다운로드 페이지](https://www.python.org/downloads/windows/)를 엽니다.
2. 페이지 위쪽의 `Python install manager` 항목에서 설치 파일을 내려받아 실행하고 `Install`을 누릅니다. Microsoft Store에서 `Python Install Manager`를 검색해 설치해도 같은 프로그램이 설치됩니다.
3. 설치가 끝나면 시작 메뉴에서 `PowerShell`을 검색해 엽니다.
4. 아래 명령을 입력하고 Enter를 누릅니다.

```bash
py install 3.14
```

Python 3.14를 내려받아 설치하는 데 1~2분 정도 걸립니다. 설치 도중 PATH에 폴더를 추가할지처럼 설정 변경을 묻는 질문이 나오면 `y`를 입력하고 Enter를 누릅니다.

설치가 끝나면 PowerShell 창을 닫고 새로 연 뒤 아래 명령을 입력합니다.

```bash
python --version
```

`Python 3.14.x`처럼 버전이 출력되면 성공입니다. `x` 자리의 숫자는 설치한 시점에 따라 다를 수 있습니다.

`python` 명령을 찾을 수 없다고 나오면 `py --version`을 입력해 봅니다. 여기서 버전이 나오면 Python은 제대로 설치된 것입니다. 이 경우 이후 문서에 나오는 `python`을 모두 `py`로 바꿔 입력하면 됩니다.

python.org 다운로드 목록에서 `Windows installer (64-bit)`를 받아 설치하는 기존 방식도 아직 제공됩니다. 이 방식으로 설치한다면 설치 첫 화면 아래쪽의 `Add python.exe to PATH`를 반드시 체크한 뒤 `Install Now`를 누릅니다.

### macOS

1. [python.org의 macOS 다운로드 페이지](https://www.python.org/downloads/macos/)를 엽니다.
2. `Stable Releases` 목록에서 `Python 3.14.x` 항목을 찾아 `macOS installer`를 내려받습니다. 파일 이름은 `python-3.14.x-macos11.pkg` 형식입니다.
3. 내려받은 `.pkg` 파일을 더블 클릭하고 안내에 따라 `계속`, `동의`, `설치`를 누릅니다. 중간에 Mac 로그인 암호를 물으면 입력합니다.
4. 설치가 끝나면 Finder의 `응용 프로그램` 폴더 안에 `Python 3.14` 폴더가 생깁니다. 이 폴더 안의 `Install Certificates.command`를 더블 클릭합니다.
5. 터미널 창이 열리고 몇 줄이 출력된 뒤 `update complete`가 보이면 이 창은 닫아도 됩니다.

4번 단계는 인터넷에서 파일을 안전하게 내려받는 데 필요한 인증서를 설치하는 과정입니다. 이 단계를 건너뛰면 프로젝트에서 공개 데이터를 내려받을 때 `CERTIFICATE_VERIFY_FAILED` 에러가 납니다.

이제 `터미널` 앱을 엽니다. `Command + Space`를 눌러 Spotlight 검색 창을 열고 `터미널`을 입력하면 찾을 수 있습니다. 터미널에 아래 명령을 입력합니다.

```bash
python3 --version
```

`Python 3.14.x`처럼 버전이 출력되면 성공입니다.

macOS에서는 `python` 대신 `python3`을 사용합니다. 이후 문서에 나오는 `python` 명령은 모두 `python3`으로 바꿔 입력하면 됩니다.

예를 들어 `python 00_hello.py`는 `python3 00_hello.py`로, `python -m pip install pandas`는 `python3 -m pip install pandas`로 입력합니다.

`Python 3.9.6`처럼 더 낮은 버전이 나오면 macOS에 원래 들어 있는 Python이 먼저 실행된 것입니다. 터미널을 완전히 종료하고 다시 연 뒤 확인합니다.

명령어 라인 개발자 도구를 설치하라는 창이 뜨는 경우도 같은 이유이므로 `취소`를 누르고 위의 설치 과정을 다시 확인합니다.

## 2. 이 저장소 내려받기

[이 저장소의 GitHub 페이지](https://github.com/potterLim/python-for-life-science-students)를 엽니다. 초록색 `Code` 버튼을 누르고 `Download ZIP`을 선택해 ZIP 파일을 내려받습니다.

ZIP 파일은 반드시 압축을 푼 뒤 사용합니다. ZIP 파일을 더블 클릭해 안을 들여다보기만 한 상태에서는 파일을 만들거나 실행할 수 없습니다.

- Windows: ZIP 파일을 마우스 오른쪽 버튼으로 누르고 `압축 풀기` 또는 `모두 압축 풀기`를 선택합니다.
- macOS: ZIP 파일을 더블 클릭하면 같은 위치에 폴더가 만들어집니다.

압축을 푼 폴더는 `문서` 폴더처럼 찾기 쉬운 위치로 옮겨 둡니다.

폴더 이름은 `python-for-life-science-students-main`처럼 끝에 `-main`이 붙어 있을 수 있습니다. 이름은 그대로 두어도 되고 `-main`을 지워도 됩니다.

폴더 안에는 아래와 같은 구조가 보입니다.

```text
python-for-life-science-students-main/
├── README.md
├── python/
└── projects/
```

이 문서에서는 이 폴더를 "저장소 폴더"라고 부릅니다. 이후 문서에서 "`projects/01_bacterial_growth_curve/` 폴더를 만든다"고 하면 저장소 폴더 안의 `projects/` 아래에 새 폴더를 만들면 됩니다.

`git`을 사용할 줄 안다면 `git clone https://github.com/potterLim/python-for-life-science-students.git`으로 받아도 됩니다.

## 3. 편집기 준비하기

`.py` 파일은 메모장으로도 만들 수 있지만 코드 편집기를 사용하는 편이 훨씬 편합니다. 여기서는 무료 편집기인 [Visual Studio Code](https://code.visualstudio.com/)를 기준으로 설명합니다.

Visual Studio Code는 처음 설치하면 메뉴가 영어로 표시됩니다. 오른쪽 아래에 한국어 언어 팩 설치를 권하는 알림이 뜨면 설치해도 됩니다. 아래 설명에서는 영어 메뉴 이름과 한국어 메뉴 이름을 함께 적었습니다.

1. Visual Studio Code를 설치하고 실행합니다.
2. 왼쪽 세로 막대에서 네모 네 개 모양의 `Extensions(확장)` 아이콘을 누릅니다. 검색 창에 `Python`을 입력하고 Microsoft가 만든 `Python` 확장의 `Install(설치)`을 누릅니다.
3. 위쪽 메뉴에서 `File > Open Folder...(파일 > 폴더 열기...)`를 누르고 2단계에서 압축을 푼 저장소 폴더를 선택합니다. macOS에서는 `File > Open...(파일 > 열기...)`으로 표시될 수 있습니다.
4. 폴더 작성자를 신뢰하는지 묻는 창이 뜨면 `Yes, I trust the authors(예, 작성자를 신뢰합니다)`를 누릅니다.
5. 위쪽 메뉴에서 `Terminal > New Terminal(터미널 > 새 터미널)`을 누르면 화면 아래쪽에 터미널이 열립니다.

Visual Studio Code의 터미널은 열려 있는 폴더 위치에서 시작합니다. 그래서 저장소 폴더를 열어 두면 이후 명령을 입력하기 편합니다.

Windows에서는 이 터미널이 PowerShell이고 macOS에서는 터미널 앱과 같은 환경입니다.

Python을 설치하기 전부터 Visual Studio Code를 켜 두었다면 Visual Studio Code를 완전히 종료하고 다시 실행합니다. 그래야 터미널이 새로 설치한 Python을 찾을 수 있습니다.

## 4. 첫 번째 `.py` 파일 실행하기

Visual Studio Code 왼쪽 탐색기에서 `python` 폴더를 마우스 오른쪽 버튼으로 누르고 `New File...(새 파일...)`을 선택합니다. 파일 이름으로 `00_hello.py`를 입력하고 Enter를 누릅니다.

파일에 아래 코드를 입력합니다.

```python
print("Hello, Python!")
```

입력했으면 `Ctrl + S`(macOS는 `Command + S`)를 눌러 저장합니다.

편집기 위쪽 파일 이름 옆에 흰 동그라미가 보이면 아직 저장하지 않은 상태입니다. 저장하지 않으면 바꾼 코드가 실행되지 않으므로 실행하기 전에는 항상 저장합니다.

이제 터미널에서 실행합니다. 먼저 `cd` 명령으로 파일이 있는 폴더로 이동한 뒤 `python 파일이름.py` 형식으로 실행합니다. macOS에서는 `python3 00_hello.py`로 입력합니다.

```bash
cd python
python 00_hello.py
```

실행 결과는 다음과 같습니다.

```text
Hello, Python!
```

이 문장이 출력되면 Python과 편집기, 터미널이 모두 준비된 것입니다.

`cd`는 터미널의 현재 위치를 다른 폴더로 옮기는 명령입니다. 터미널의 명령 입력 줄 앞부분에 현재 위치가 표시되므로 명령을 입력하기 전에 확인하는 습관을 들이면 좋습니다.

파일이 없는 위치에서 실행하면 `No such file or directory` 같은 에러가 납니다. 이때는 현재 위치가 파일이 있는 폴더인지 확인합니다.

저장소 폴더로 돌아가려면 `cd ..`로 한 단계 위 폴더로 이동하거나, 지금 쓰는 터미널을 닫고 `Terminal > New Terminal`로 새 터미널을 엽니다.

Visual Studio Code 편집기 오른쪽 위의 실행 버튼(▷)을 눌러 실행할 수도 있습니다. 다만 이 버튼은 Visual Studio Code가 고른 Python으로 실행하므로 터미널에서 실행한 결과와 다를 수 있습니다.

이 저장소의 문서는 모두 터미널에서 명령을 입력해 실행하는 방법을 기준으로 설명합니다.

### 코드를 바꾼 뒤 다시 실행하기

이후 문서에서는 "파일 아래쪽에 코드를 이어서 입력하고 실행해 보세요"라는 안내가 계속 나옵니다. 그때마다 파일을 저장하고 같은 명령으로 다시 실행하면 됩니다.

```bash
python 00_hello.py
```

터미널에서 위쪽 방향키(↑)를 누르면 방금 입력한 명령이 다시 나타나므로 매번 새로 입력하지 않아도 됩니다.

파일은 항상 위에서부터 끝까지 다시 실행됩니다. 그래서 앞에서 입력한 코드의 출력도 함께 다시 나옵니다.

## 5. 라이브러리 설치하기

프로젝트에서는 `pandas`, `matplotlib` 같은 라이브러리를 사용합니다. 라이브러리는 터미널에서 아래 형식의 명령으로 설치합니다.

```bash
python -m pip install pandas matplotlib
```

설치가 끝나면 마지막 부분에 `Successfully installed`로 시작하는 줄이 출력됩니다. 이미 설치되어 있다면 `Requirement already satisfied`가 출력되는데 이것도 정상입니다.

pip 자체를 새 버전으로 바꾸라는 `notice` 문장이 함께 나올 수 있지만 무시해도 됩니다.

각 프로젝트 문서의 1단계에서 그 프로젝트에 필요한 설치 명령을 안내합니다. 모든 프로젝트에 필요한 라이브러리를 한 번에 설치하고 싶다면 아래 명령을 실행합니다.

```bash
python -m pip install numpy pandas matplotlib scikit-image pillow biopython ultralytics
```

`ultralytics`는 프로젝트 5에서 사용하는 YOLO 라이브러리입니다. 함께 설치되는 딥러닝 라이브러리 때문에 다운로드 용량이 크고 설치에 몇 분이 걸릴 수 있습니다.

설치가 제대로 되었는지는 아래 명령으로 확인할 수 있습니다. 라이브러리를 불러오기만 하고 `OK`를 출력하는 짧은 Python 코드를 실행하는 명령입니다.

```bash
python -c "import numpy, pandas, matplotlib, skimage, PIL, Bio, ultralytics; print('OK')"
```

`OK`가 출력되면 모든 라이브러리가 준비된 것입니다. `ModuleNotFoundError`가 나오면 에러 메시지에 나온 라이브러리가 설치되지 않은 것입니다.

`skimage`는 `scikit-image`, `PIL`은 `pillow`, `Bio`는 `biopython`을 불러올 때 쓰는 이름입니다.

### 가상환경을 쓰고 싶다면

가상환경은 프로젝트마다 라이브러리를 따로 설치해 두는 공간입니다. 처음에는 쓰지 않아도 실습을 진행할 수 있습니다.

이미 다른 용도로 Python을 쓰고 있어서 라이브러리가 섞이는 것이 걱정된다면 저장소 폴더에서 아래처럼 만들 수 있습니다.

```bash
python -m venv .venv
```

가상환경을 켜는 명령은 운영체제마다 다릅니다.

| 운영체제 | 가상환경 켜기 |
| --- | --- |
| Windows PowerShell | `.venv\Scripts\Activate.ps1` |
| macOS 터미널 | `source .venv/bin/activate` |

Windows에서 "스크립트를 실행할 수 없으므로" 같은 에러가 나면 PowerShell에서 `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`를 한 번 실행한 뒤 다시 켜 봅니다.

가상환경이 켜지면 터미널 앞부분에 `(.venv)`가 표시됩니다. 터미널을 새로 열 때마다 다시 켜야 하고 라이브러리도 가상환경이 켜진 상태에서 설치해야 합니다.

가상환경 안에서는 macOS에서도 `python` 명령을 그대로 사용할 수 있습니다.

## 자주 생기는 문제

### `python`을 입력했는데 명령을 찾을 수 없다고 나오는 경우

Python을 설치하기 전에 열어 둔 터미널은 새로 설치한 Python을 찾지 못합니다. 터미널을 닫고 새로 연 뒤 다시 실행합니다. Visual Studio Code의 터미널이라면 Visual Studio Code를 완전히 종료하고 다시 실행합니다.

Windows에서는 `py --version`이 동작하는지 확인합니다. 버전이 나오면 이후 문서의 `python`을 `py`로 바꿔 입력하면 됩니다. macOS에서는 `python` 대신 `python3`을 입력했는지 확인합니다.

기존 방식의 Windows 설치 파일로 설치했다면 `Add python.exe to PATH`를 체크하지 않았을 가능성이 큽니다. 설치 파일을 다시 실행해 `Modify`를 선택하거나 Python을 지우고 다시 설치하면서 해당 항목을 체크합니다.

### Windows에서 `python`을 입력하면 Microsoft Store가 열리는 경우

Windows에 기본으로 들어 있는 바로가기가 실행된 것입니다. 1단계의 Windows 설치 과정을 마쳤는지 확인한 뒤 터미널을 새로 열어 다시 실행합니다.

기존 방식의 설치 파일로 설치했는데도 계속 Store가 열린다면 Windows `설정 > 앱 > 고급 앱 설정 > 앱 실행 별칭`에서 `앱 설치 관리자`의 `python.exe`, `python3.exe` 항목을 끕니다.

### 라이브러리 설치가 실패하는 경우

`No matching distribution found` 같은 에러가 나오면 설치한 Python 버전이 너무 최신이라 그 라이브러리가 아직 지원하지 않는 경우가 많습니다. `python --version`으로 버전을 확인하고, 3.14보다 높다면 1단계로 돌아가 Python 3.14를 설치합니다.

Windows의 `Python install manager`를 사용하고 있다면 `py install 3.14`로 3.14를 추가로 설치할 수 있습니다. 이때는 `py -V:3.14 -m pip install ...`처럼 버전을 지정해 라이브러리를 설치하고 `py -V:3.14 파일이름.py`로 실행합니다.

### 라이브러리를 설치했는데 `ModuleNotFoundError`가 나는 경우

라이브러리를 설치한 Python과 코드를 실행한 Python이 서로 다를 수 있습니다. 설치와 실행을 같은 명령으로 시작하세요.

예를 들어 `python -m pip install ...`으로 설치했다면 `python analysis.py`로 실행합니다. Visual Studio Code의 실행 버튼(▷) 대신 터미널에서 실행했는지, 가상환경을 쓰고 있다면 켜져 있는지도 확인합니다.

### macOS에서 데이터를 내려받을 때 `CERTIFICATE_VERIFY_FAILED`가 나는 경우

인증서 설치 단계를 건너뛴 경우입니다. Finder의 `응용 프로그램 > Python 3.14` 폴더에서 `Install Certificates.command`를 더블 클릭한 뒤 다시 실행합니다.

### 한글이 깨져 보이는 경우

파일을 저장할 때 인코딩이 UTF-8인지 확인합니다. Visual Studio Code는 기본값이 UTF-8이므로 보통 따로 설정하지 않아도 됩니다.

## 마무리

여기서 기억하면 좋은 내용은 다음입니다.

```text
Python 버전은 python --version으로 확인한다. macOS에서는 python 대신 python3을 쓴다.
Visual Studio Code에서는 압축을 푼 저장소 폴더를 열고 작업한다.
코드를 바꾸면 먼저 저장한 뒤 다시 실행한다.
터미널에서는 cd로 파일이 있는 폴더로 이동한 뒤 python 파일이름.py로 실행한다.
라이브러리는 python -m pip install로 설치하고, 설치와 실행에는 같은 Python을 쓴다.
```
