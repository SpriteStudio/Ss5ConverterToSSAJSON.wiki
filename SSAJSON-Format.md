## SSAJSON Format
  
----

- SSP for HTML5 (.json)
 `SsToHtml5 -i NewAnimation_anime_1.ssax --json`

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
	// Followings are omittable parameters. 
	Int		pivot offset-X		default=0
	Int		pivot offset-Y		default=0
	Int		flip-H				defalut=false
	Int		flip-V				defalut=false
	Float	opacity				default=1.0
	Int		alpha blend type	default=mix
	// Vertex deformation value means pixel unit offset for each vertex. default=0
	Int		vertex deformation-LeftTop-X
	Int		vertex deformation-LeftTop-Y
	Int		vertex deformation-RightTop-X
	Int		vertex deformation-RightTop-Y
	Int		vertex deformation-LeftBottom-X
	Int		vertex deformation-LeftBottom-Y
	Int		vertex deformation-RightBottom-X
	Int		vertex deformation-RightBottom-Y
```