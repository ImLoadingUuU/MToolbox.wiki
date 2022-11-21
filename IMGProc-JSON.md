# Intro
In IMGProc JSON, you must create an Array called "objects".
Each object in the "objects" Array need a Object 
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
 * X,Y - Position
 * Font - `<Font Size>`px `<Font Name>`
 * URL - Only for Images (Image URL)

# Example 
```json
{
 "x": 500,
 "y": 100,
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