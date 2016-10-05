## SSAJSON Format
  
----

- SSAJSONのデータフォーマット  

### About anime data
```
	images			sspj内で使用しているテクスチャ名
	name			ssae名_モーション名
	fps				アニメーションの再生FPS
	CanvasWidth		基準枠の幅
	CanvasHeight	基準枠の高さ
	MarginWidth		基準枠の原点X
	MarginHeight	基準枠の原点Y
	parts			アニメーションに含まれるパーツ名
```

### About frame data

```
	Int		part ID パーツ名に対応するパーツID
	Int		reference image ID テクスチャ名に対応するID
	Int		source rect-Left テクスチャ内のセルの開始X座標
	Int		source rect-Top テクスチャ内のセルの開始Y座標
	Int		source rect-Width テクスチャ内のセルの幅
	Int		source rect-Height テクスチャ内のセルの高さ
	Float	position-X
	Float	position-Y
	Float	angle (=Z axis rotation)
	Float	scale-X
	Float	scale-Y
	Int		pivot offset-X		default=0
	Int		pivot offset-Y		default=0
	Int		flip-H				defalut=false
	Int		flip-V				defalut=false
	Float	opacity				default=1.0
	Int		alpha blend type	default=mix
	Int		vertex deformation-LeftTop-X
	Int		vertex deformation-LeftTop-Y
	Int		vertex deformation-RightTop-X
	Int		vertex deformation-RightTop-Y
	Int		vertex deformation-LeftBottom-X
	Int		vertex deformation-LeftBottom-Y
	Int		vertex deformation-RightBottom-X
	Int		vertex deformation-RightBottom-Y
	//Ver1.0.4 addData
	Int		color Label		default=0
	Int		color blend type	default=mix
	Int		vertex color-LeftTop-RGBA
	Int		vertex color-RightTop-RGBA
	Int		vertex color-LeftBottom-RGBA
	Int		vertex color-RightBottom-RGBA
	float	vertex position-LeftTop-X
	float	vertex position-LeftTop-Y
	float	vertex position-RightTop-X
	float	vertex position-RightTop-Y
	float	vertex position-LeftBottom-X
	float	vertex position-LeftBottom-Y
	float	vertex position-RightBottom-X
	float	vertex position-RightBottom-Y

```