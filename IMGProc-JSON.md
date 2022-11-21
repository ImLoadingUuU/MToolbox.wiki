# Intro
In IMGProc JSON, you must create an Array called "objects".
Each object in the "objects" Array need a Object 
## Image Options
```json
 {
  "x": 500,
  "y": 100,
  "objects": []
  "useDataURL": false,
 }
```
* `useDataURL` return Base64 Encode Image, can `<img src="URL"> </img>`
* `x,y` size
* `objects` Object to add Into Images(Text,Images,etc.) 

## Object Options

```json
  {
   "type": "text",
   "x": "30",
   "y": "30",
   "text": "Am i cute",
   "font": "20px Roboto"
   },
```
* Type - Text / Images
### Text
 * X,Y - Position
 * Font - `<Font Size>`px `<Font Name>`
 * Text - Text
 * fillStyle - Text Color
 ### Images
* x,y - Position
 * width,height - Image Width
* URL - Only for Images (Image URL)

# ImageLayer
```json
"objects": [
  {
   "type": "text",
   "x": "30",
   "y": "30",
  
   "text": "Im cute",
   "font": "20px Roboto"
  },
    {
   "type": "text",
   "x": "30",
   "y": "40",
   "text": "Do you agree",
   "font": "10px Roboto"
  }
 ]
```
`Im cute` is First,so `Im cute` < `Do you agree`
# Example 
```json
{
 "x": 500,
 "y": 100,
"useDataURL": true,
 "objects": [
  {
   "type": "text",
   "x": "30",
   "y": "30",
  
   "text": "Im cute",
   "font": "20px Roboto"
  },
    {
   "type": "text",
   "x": "30",
   "y": "40",
   "text": "Do you agree",
   "font": "10px Roboto"
  }
 ]
}
```