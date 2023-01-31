## 1. 만보기

## 2. 자동 슬라이드 배너
- Viewpager2를 이용하여 슬라이드 배너를 만들어줌
```kotlin
import android.view.LayoutInflater
import android.view.ViewGroup
import android.widget.ImageView
import androidx.recyclerview.widget.RecyclerView

class ViewpagerAdapter (var adImgArray : ArrayList<Int>):
        RecyclerView.Adapter<ViewpagerAdapter.PagerViewHolder>() {

	// 배너 넣을 자리
    inner class PagerViewHolder(parent: ViewGroup) : RecyclerView.ViewHolder
        (LayoutInflater.from(parent.context).inflate(R.layout.viewpager_adbanner, parent, false)) {
            val adBanner = itemView.findViewById<ImageView>(R.id.ad_img)
        }
	
    // 근데 이 함수는 무슨역할일까
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) = PagerViewHolder((parent))
	
    // 돌릴 배너 array의 사이즈를 가지고 오는 함수
    override fun getItemCount(): Int = adImgArray.size
	
    // 어떤 이미지가 들어가있을지 결정해주는 함수?
    override fun onBindViewHolder(holder: PagerViewHolder, position: Int) {
        holder.adBanner.setImageResource(adImgArray[position])
    }
}    
```

- Viewpager2 전용 xml 파일 만들어주기
```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <ImageView
        android:id="@+id/ad_img"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:srcCompat="@drawable/ad_banner1"/>


</androidx.constraintlayout.widget.ConstraintLayout>
```

- Viewpager2를 넣을 Fragment에 공간 만들어주기
```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    xmlns:tools="http://schemas.android.com/tools"
    android:orientation="vertical"
    android:visibility="visible">
    
    <androidx.viewpager2.widget.ViewPager2
                    android:id="@+id/adView"
                    android:layout_width="match_parent"
                    android:layout_height="match_parent" />


</LinearLayout>
```

- 슬라이드 배너가 들어갈 Fragment의 kt file + 자동으로 넘어가도록 Thread 이용하기
```kotlin
class HomeFragment : Fragment() {

    // 자동 배너를 위한 변수들
    lateinit var viewPagerAd : ViewPager2  // viewpager2이용할 예정 -> 배너 이미지들 삽입
    var currentPosition = 0  // page 수 확인을 통해 다시 처음으로 돌아가도록 함
    
    // 페이지를 확인하고 계속해서 돌아갈 수 있도록 확인해주는 handler ...?
    val handler = Handler(Looper.getMainLooper()) {
        setPage()
        true
    }


    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?
    ): View? {
		
        // activity에서만 사용 가능한 메소드를 사용하기 위해 액티비티를 불러옴
        val view = inflater.inflate(R.layout.fragment_home, container, false)
        val hActivity = activity as HomeActivity


        // 배너광고
        // fragment 전환 후 다시 돌아오는 경우 슬라이드 배너가 좀더 빠르게 혹은 랜덤으로 넘어가버림
        // thread가 제대로 적용되지 않는 것으로 보임
        // 어떻게 해결해야할까?
        viewPagerAd = view.findViewById(R.id.adView)
        viewPagerAd.adapter = ViewpagerAdapter(getAdBanners())
        viewPagerAd.orientation = ViewPager2.ORIENTATION_HORIZONTAL
        var thread = Thread(PagerRunnable())
        thread.start()
        
   }

    // 배너 이미지가 들어간 array를 만드는 함수
    private fun getAdBanners() : ArrayList<Int> {
        return arrayListOf<Int> (
            R.drawable.ad_banner1,
            R.drawable.ad_banner2
                )
    }
    // 페이지가 2페이지가 되면 다시 처음으로 돌아가서 배너를 돌리도록 함
    fun setPage() {
        if(currentPosition == 2) currentPosition = 0
        viewPagerAd.setCurrentItem(currentPosition, true)
        currentPosition += 1
    }
    // 자동으로 배너 넘기기
    inner class PagerRunnable : Runnable {
        override fun run() {
            while (true) {
                try {
                    Thread.sleep(3000)
                    handler.sendEmptyMessage(0)
                } catch (e: InterruptedException) {
                    Log.d("interupt", "interupt발생")
                }
            }
        }
    }

}
```

- 해당 코드의 문제점은 Fragment의 전환 후 슬라이드 배너가 돌아가는 속도가 멋대로 바뀜
- 아마도 Fragment의 생명주기를 이용하면 해결될 것 같다는 추측만 함


## 3. 분리수거 안내 Dialog 
- 이미지버튼이 들어가있는 xml
```xml
<LinearLayout
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_weight="1"
                android:orientation="vertical">

                <!-- 상단 3개 -->
                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="horizontal"
                    android:layout_marginTop="133dp"
                    android:paddingLeft="10dp"
                    android:paddingRight="10dp">

                    <ImageButton
                        android:id="@+id/btnTrash"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:adjustViewBounds="true"
                        android:paddingRight="5dp"
                        android:layout_marginLeft="41dp"
                        android:layout_marginRight="5dp"
                        android:scaleType="fitXY"
                        android:background="@drawable/trash_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                    <ImageButton
                        android:id="@+id/btnGlass"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:adjustViewBounds="true"
                        android:paddingRight="5dp"
                        android:layout_marginRight="5dp"
                        android:scaleType="fitXY"
                        android:background="@drawable/glass_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                    <ImageButton
                        android:id="@+id/btnPaper"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:adjustViewBounds="true"
                        android:scaleType="fitXY"
                        android:background="@drawable/paper_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                </LinearLayout>

                <!-- 하단 3개 -->
                <LinearLayout
                    android:layout_width="match_parent"
                    android:layout_height="wrap_content"
                    android:orientation="horizontal"
                    android:paddingLeft="10dp"
                    android:paddingRight="10dp">

                    <ImageButton
                        android:id="@+id/btnPlastic"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:layout_marginLeft="41dp"
                        android:paddingRight="5dp"
                        android:layout_marginRight="5dp"
                        android:layout_marginTop="5dp"
                        android:layout_marginBottom="5dp"
                        android:scaleType="fitXY"
                        android:background="@drawable/plastic_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                    <ImageButton
                        android:id="@+id/btnVinyl"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:paddingRight="5dp"
                        android:scaleType="fitXY"
                        android:layout_marginRight="5dp"
                        android:layout_marginTop="5dp"
                        android:layout_marginBottom="5dp"
                        android:background="@drawable/vinyl_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                    <ImageButton
                        android:id="@+id/btnCan"
                        android:layout_width="100dp"
                        android:layout_height="100dp"
                        android:scaleType="fitXY"
                        android:layout_marginTop="5dp"
                        android:layout_marginBottom="5dp"
                        android:background="@drawable/can_btn2"
                        tools:ignore="SpeakableTextPresentCheck" />

                </LinearLayout>

            </LinearLayout>

```
- 무슨 생각으로 이렇게 배열을 했을까요? Grid layout이나 Table layout을 쓰는게 더 나았을텐데...

- Dialog를 띄워줄 Fragment의 kt file
```kotlin
import android.app.AlertDialog
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.util.Log
import androidx.fragment.app.Fragment
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import android.widget.ImageButton

class HomeFragment : Fragment() {

    // 분리수거 안내 버튼
    lateinit var btnTrash : ImageButton
    lateinit var btnGlass: ImageButton
    lateinit var btnPaper: ImageButton
    lateinit var btnPlastic : ImageButton
    lateinit var btnVinyl : ImageButton
    lateinit var btnCan : ImageButton


    override fun onCreateView(
        inflater: LayoutInflater, container: ViewGroup?, savedInstanceState: Bundle?
    ): View? {

        val view = inflater.inflate(R.layout.fragment_home, container, false)

        val hActivity = activity as HomeActivity

        // 버튼 클릭 시 분리수거 방법
        btnTrash = view.findViewById(R.id.btnTrash)
        btnGlass = view.findViewById(R.id.btnGlass)
        btnPaper = view.findViewById(R.id.btnPaper)
        btnPlastic = view.findViewById(R.id.btnPlastic)
        btnVinyl = view.findViewById(R.id.btnVinyl)
        btnCan = view.findViewById(R.id.btnCan)
		
        // 일반 쓰레기
        btnTrash.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_trash, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("일반쓰레기 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()
        }
		
        // 유리
        btnGlass.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_glass, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("유리 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()

        }
		
        // 종이
        btnPaper.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_paper, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("종이 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()

        }
	// 플라스틱
        btnPlastic.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_plastic, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("플라스틱 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()
        }
		
        // 비닐
        btnVinyl.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_vinyl, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("비닐 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()
        }
		// 캔
        btnCan.setOnClickListener {
            var dialogView = View.inflate(hActivity, R.layout.dialog_can, null)
            var dlg = AlertDialog.Builder(hActivity)
            dlg.setTitle("캔 배출 방법")
            dlg.setView(dialogView)
            dlg.setCancelable(true)
            dlg.setPositiveButton("확인", null)
            dlg.show()
        }


        return view
    }


}
```

- 각 버튼별로 ImageView가 있는 xml 파일을 만들어주고, 해당 xml 파일을 가져와 setView 함수에 이용