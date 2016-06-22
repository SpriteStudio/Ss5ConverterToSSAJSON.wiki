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
	Int		part ID
	Int		reference image ID
	Int		source rect-Left
	Int		source rect-Top
	Int		source rect-Width
	Int		source rect-Height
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
```