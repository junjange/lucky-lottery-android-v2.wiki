
# Android View에서 Jetpack Compose로 마이그레이션 해보자!

이전에 개발한 행운복권 앱은 Android View를 사용하여 UI를 개발했다. 그러나 UI 개발을 더 쉽게 하고 코드의 가독성과 유지보수성을 향상시키기 위해 Jetpack Compose로의 마이그레이션을 진행하게 되었다.  


## `Android View`


![image](https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/b6199ab5-8565-423d-80a5-d78990ec96ba)

<p>
<img src="https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/b4fd60d6-0614-48c3-9f16-3b0d535847fa" width="15%"/>
<img src="https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/c94f5e70-667e-4238-bf5a-dbc2d40ca9f0" width="15%"/>
<img src="https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/fb485e45-8d6f-4b6a-a1bf-5ddcc1568724" width="15%"/>
<img src="https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/b4fd60d6-0614-48c3-9f16-3b0d535847fa" width="15%"/>
<img src="https://github.com/junjange/lucky-lottery-android-v2/assets/69571848/bac74e3e-b70c-4a27-b8c7-52e3204e2143" width="15%"/>


</p>


로또 볼을 Android View를 사용하여 구현할 때는 여러 개의 XML 파일을 만들어야 했고, 각각의 색상이 다른 경우에는 그만큼 파일을 추가해야 했다. 
또한, View를 재사용하기 위해서는 필요에 따라 속성 값 변경이 필요한 번거로움이 있었다.

## `Jetpack Compose`

```kotlin
@Composable
fun LottoBall(
    lottoType: LottoType,
    lottoColor: Color,
    lottoTitle: String,
) {
    Surface(
        modifier = Modifier.size(30.dp),
        border = if (lottoType == LottoType.LOTTO720) BorderStroke(
            width = 4.dp,
            color = lottoColor
        ) else null,
        shape = CircleShape
    ) {
        Box(
            modifier = Modifier
                .fillMaxSize()
                .background(color = if (lottoType == LottoType.LOTTO720) LottoTheme.colors.white else lottoColor)
        ) {
            Text(
                modifier = Modifier.align(Alignment.Center),
                text = lottoTitle,
                textAlign = TextAlign.Center,
                style = LottoTheme.typography.body3.copy(
                    fontWeight = FontWeight.Bold,
                    color = if (lottoType == LottoType.LOTTO720) LottoTheme.colors.black else LottoTheme.colors.white
                ),
            )
        }
    }
}
```

위처럼 Compose를 통해 UI를 Kotlin 코드로 구현함으로써, 한 두 줄의 코드 변경으로 다양한 UI를 손쉽게 만들 수 있다. 
XML 파일의 추가 없이 코드 작성이 가능하므로 불필요한 번거로움이 없어져 구현이 간편해졌다. 
따라서 위 코드를 활용하여 모든 로또 볼을 만들 수 있다. 


이처럼 UI 개발을 더 쉽게 하고 코드의 가독성과 유지보수성을 향상시키기 위해 Jetpack Compose로의 마이그레이션을 진행하게 되었다. 이로써 앱의 디자인, 상태 관리, 이벤트 핸들링 등을 개선하여 더 나은 사용자 경험을 제공할 수 있게 되었다. Jetpack Compose는 XML을 사용하지 않고 Kotlin 기반의 DSL을 활용하여 선언적으로 UI를 정의하는데, 이러한 변경을 통해 더 직관적이고 간결한 코드를 통해 효율적이고 풍부한 UI를 구현할 수 있다.
