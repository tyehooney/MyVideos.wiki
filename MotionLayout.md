### MotionLayout
- 동작에 반응하는 기능을 추가한 `ConstraintLayout`의 sub class
- 본 프로젝트에서는 Youtube에서의 예시처럼 동영상 플레이어 화면을 확장/축소하는 UI 기능에 사용  
<img src="https://user-images.githubusercontent.com/48874574/149080253-cd552e9d-dd91-458d-820e-04b946bfdc2e.gif" width="20%"></img>  

#### 1. 화면 레이아웃 구성
- 동영상 리스트 화면(MainActivity) 레이아웃
```xml
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">

        <com.tyehooney.myvideos.presentation.ui.video_list.VideoPlayerRecyclerView
            android:id="@+id/rv_video_list"
            .../>

        <ProgressBar
            android:id="@+id/pb_video_list"
            .../>

        <!--    동영상 플레이어 Fragment를 보여주는 FrameLayout    -->
        <FrameLayout
            android:id="@+id/fl_video_container"
            android:layout_width="0dp"
            android:layout_height="0dp"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintBottom_toBottomOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintEnd_toEndOf="parent"/>
    </androidx.constraintlayout.widget.ConstraintLayout>
```
- 동영상 플레이어 화면(VideoPlayerFragment) 레이아웃
```xml
    <!--    Fragment 최상단에 MotionLayout 설정    -->
    <androidx.constraintlayout.motion.widget.MotionLayout
        android:id="@+id/ml_player_screen"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/transparent"
        app:layoutDescription="@xml/fragment_video_player_xml_constraintlayout_scene">

        <androidx.constraintlayout.widget.ConstraintLayout
            android:id="@+id/cl_video"
            ... />

        <com.google.android.exoplayer2.ui.AspectRatioFrameLayout
            android:id="@+id/arfl_video"
            ...>

            <com.google.android.exoplayer2.ui.StyledPlayerView
                android:id="@+id/spv_video"
                ... />
        </com.google.android.exoplayer2.ui.AspectRatioFrameLayout>

        <ImageView
            android:id="@+id/iv_btn_close"
            ... />

        <ImageView
            android:id="@+id/iv_btn_play_pause"
            ... />

        <TextView
            android:id="@+id/tv_video_title_collapsed"
            ... />

        <androidx.constraintlayout.widget.ConstraintLayout
            android:id="@+id/cl_video_info"
            ... />

        <TextView
            android:id="@+id/tv_video_title"
            ... />

        <TextView
            android:id="@+id/tv_video_date"
            ... />
    </androidx.constraintlayout.motion.widget.MotionLayout>
```
- 초기에 `ConstraintLayout`을 root 레이아웃으로 두고 작성한 후, IDE 내 레이아웃 미리보기 화면에서 `Convert to MotionLayout` 기능 사용
- `Convert to MotionLayout` 기능을 사용하여 `MotionLayout`으로 전환함과 동시에 res/xml 디렉토리에 `MotionScene` xml 파일 자동 생성
```xml
<MotionScene 
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:motion="http://schemas.android.com/apk/res-auto">

    <Transition
        motion:constraintSetEnd="@+id/end"
        motion:constraintSetStart="@id/start">
       <KeyFrameSet>

       </KeyFrameSet>
    </Transition>

    <ConstraintSet android:id="@+id/start">

    </ConstraintSet>

    <ConstraintSet android:id="@+id/end">
    
    </ConstraintSet>
</MotionScene>
```
#### 2. 동작 전/후 상태별 View 상태 수정
- `MotionLayout`의 직속 child view들을 MotionScene의 상태에 따른 속성 설정 가능
- 각 View의 Constraint 속성(layout_width, layout_height, 다른 View와의 관계 등), View 속성(alpha, scale, rotate 둥) 설정  
동작 시작 상태  
![start](https://user-images.githubusercontent.com/48874574/149084451-eff83e7e-ad02-480a-a81d-6cbb65b1edd0.png)  
동작 종료 상태  
![end](https://user-images.githubusercontent.com/48874574/149084469-520ba00e-5d7b-4dc9-8b2b-28572db6d8df.png)  

- 동작 중간(`Transition`) 과정에서도 특정 시간에 View의 속성을 설정할 수 있음
    - PlayerView를 담고 있는 `ConstraintLayout`을 축소 동작의 70% 부분까지 초기 width를 유지하도록 `KeyPosition` 속성을 다음과 같이 설정  
    ![trst](https://user-images.githubusercontent.com/48874574/149086776-2e006ffb-79d1-40ae-9691-d408ab96d8dd.png)  
    - 여기서 주로 사용된 `motion:keyPositionType` 속성에 사용되는 값의 역할 정리
        - `motion:percentX`, `motion:percentY` 속성의 값을 정하는 **기준**을 설정하는 속성
        - `parentRelative` : `percentX`, `percentY`값을 **상위 뷰를 기준**으로 지정
        - `deltaRelative` : `percentX`, `percentY`값을 **전체 모션 시퀀스에서 이동하는 거리를 기준**으로 지정
        - `pathRelative` : x축은 타겟 뷰가 경로를 따라 이동하는 방향이며 0이 시작 위치이고 1이 최종 위치를 나타내고, y축은 X 축과 수직이며 양수 값은 경로 왼쪽에, 음수 값은 오른쪽을 표시함. View의 초기 위치는 (0,0), 최종 위치는 (1,0)로 표시
        - [참고자료](https://developer.android.com/training/constraint-layout/motionlayout/ref/keyposition?hl=ko)

    - `Transition`의 KeyFrame 타임라인을 드래그하면서 시간에 따른 동작을 미리보기로 확인  
    ![www](https://user-images.githubusercontent.com/48874574/149089690-aa322a23-e5d6-47fa-9deb-ccd22f6cd161.gif)

#### 3. Custom MotionLayout 생성
- Youtube 앱에서 제공되는 동작 특성상 `MotionLayout`을 커스텀화하는 작업 필요
    - 동영상 View의 터치 동작을 더 상세하게 구현하기 위함
    - Custom MotionLayout 생성자 부분
```kotlin
class PlayerScreenMotionLayout @JvmOverloads constructor(
    context: Context,
    attributeSet: AttributeSet? = null,
    defStyle: Int = 0
) : MotionLayout(context, attributeSet, defStyle) {
```
- 동영상 플레이어 화면 root 레이아웃을 해당 cutom MotionLayout으로 변경
```xml
    <com.tyehooney.myvideos.presentation.ui.PlayerScreenMotionLayout
        android:id="@+id/ml_player_screen"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/transparent"
        app:layoutDescription="@xml/fragment_video_player_xml_constraintlayout_scene">
    ...
```
- `GestureDetector` 인스턴스 선언 및 설정
    - 스크롤 동작시 터치가 발생하는 위치가 `MotionLayout` 동작의 타겟 View의 위치에 해당하는지 검사
    - 단순 탭 동작인 경우 `MotionLayout`의 초기 상태로 돌아감
```kotlin
    private val gestureDetector = GestureDetector(
        context, object : GestureDetector.SimpleOnGestureListener() {
            override fun onScroll(
                event: MotionEvent,
                e2: MotionEvent?,
                distanceX: Float,
                distanceY: Float
            ): Boolean {
                containerView?.getHitRect(touchRect)
                return touchRect.contains(event.x.toInt(), event.y.toInt())
            }

            override fun onSingleTapConfirmed(e: MotionEvent?): Boolean {
                transitionToStart()
                return false
            }
        }
    )
```
- `CustomMotionLayout`의 `onInterceptTouchEvent()` overriding
    - `gestureDetector`의 터치동작에 따라 MotionEvent의 Intercept 동작 여부 판단
```kotlin
    override fun onInterceptTouchEvent(event: MotionEvent?): Boolean {
        return gestureDetector.onTouchEvent(event)
    }
```

#### 4. TransitionListener 설정
- 비디오 플레이어 화면 Fragment에서 `MotionLayout`의 `TransitionListener` 설정
    - TransitionListener로 MotionLayout의 상태(시작, 종료), 동작 중간(progress)의 변화에 따른 이벤트 발생 가능
    - MotionLayout 상태에 따른 `PlayerView`의 controller 사용 여부 변경
    - MotionLayout 상태에 따른 동영상 재생, 일시정지, 닫기 버튼 활성화 여부 판단
```kotlin
    private fun initMotionLayout() {
        binding.mlPlayerScreen.setTransitionListener(object : MotionLayout.TransitionListener {
            override fun onTransitionStarted(
                motionLayout: MotionLayout?,
                startId: Int,
                endId: Int
            ) {}

            override fun onTransitionChange(
                motionLayout: MotionLayout?,
                startId: Int,
                endId: Int,
                progress: Float
            ) {}

            override fun onTransitionCompleted(motionLayout: MotionLayout?, currentId: Int) {
                binding.spvVideo.useController = currentId == R.id.start
                _isExpanded = currentId == R.id.start
                binding.ivBtnPlayPause.isClickable = currentId == R.id.end
                binding.ivBtnClose.isClickable = currentId == R.id.end
            }

            override fun onTransitionTrigger(
                motionLayout: MotionLayout?,
                triggerId: Int,
                positive: Boolean,
                progress: Float
            ) {}
        })
    }
```