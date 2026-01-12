# class `RDDLib::pdfv::CRDVLayoutDualH` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH}

```
class RDDLib::pdfv::CRDVLayoutDualH
  : public RDDLib::pdfv::CRDVLayout
```  

inner class

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVLayoutDualH`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a80a375055f8f6ff20deb3be8ede46b35)`(`[`SCALEMODE`](docs/wiki/SCALEMODE.md#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a1f2c1e0d10df80f6c537249a47554cec)` scale_mode,`[`ALIGNTYPE`](docs/wiki/ALIGNTYPE.md#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2179078191b45fff03de3f233f9f5620)` align_type,bool rtol,const bool * vert_dual,int vert_dual_cnt,const bool * horz_dual,int horz_dual_cnt)` | 
`public inline virtual  `[`~CRDVLayoutDualH`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a25be85d76455a6ced0d3a6d31d206fd8)`()` | 
`public inline virtual int `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2191067afc19632582f3153a244efe1b)`(double vx,double vy)` | 
`public inline void `[`layout_ltor`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1aab85dbb99b16a65d839e368219e88c16)`(double scale,bool * para,int para_cnt)` | 
`public inline virtual void `[`vLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a156f8cd6f5d8b10884b63a2b356cda8f)`(double scale)` | 
`enum `[`SCALEMODE`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a1f2c1e0d10df80f6c537249a47554cec) | 
`enum `[`ALIGNTYPE`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2179078191b45fff03de3f233f9f5620) | 

## Members

#### `public inline  `[`CRDVLayoutDualH`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a80a375055f8f6ff20deb3be8ede46b35)`(`[`SCALEMODE`](docs/wiki/SCALEMODE.md#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a1f2c1e0d10df80f6c537249a47554cec)` scale_mode,`[`ALIGNTYPE`](docs/wiki/ALIGNTYPE.md#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2179078191b45fff03de3f233f9f5620)` align_type,bool rtol,const bool * vert_dual,int vert_dual_cnt,const bool * horz_dual,int horz_dual_cnt)` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a80a375055f8f6ff20deb3be8ede46b35}

#### `public inline virtual  `[`~CRDVLayoutDualH`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a25be85d76455a6ced0d3a6d31d206fd8)`()` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a25be85d76455a6ced0d3a6d31d206fd8}

#### `public inline virtual int `[`vGetPage`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2191067afc19632582f3153a244efe1b)`(double vx,double vy)` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2191067afc19632582f3153a244efe1b}

#### `public inline void `[`layout_ltor`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1aab85dbb99b16a65d839e368219e88c16)`(double scale,bool * para,int para_cnt)` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1aab85dbb99b16a65d839e368219e88c16}

#### `public inline virtual void `[`vLayout`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a156f8cd6f5d8b10884b63a2b356cda8f)`(double scale)` {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a156f8cd6f5d8b10884b63a2b356cda8f}

#### `enum `[`SCALEMODE`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a1f2c1e0d10df80f6c537249a47554cec) {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a1f2c1e0d10df80f6c537249a47554cec}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
SCALE_NONE            | 
SCALE_SAME_WIDTH            | 
SCALE_SAME_HEIGHT            | 
SCALE_FIT            | 

#### `enum `[`ALIGNTYPE`](#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2179078191b45fff03de3f233f9f5620) {#classRDDLib_1_1pdfv_1_1CRDVLayoutDualH_1a2179078191b45fff03de3f233f9f5620}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
ALIGN_CENTER            | 
ALIGN_TOP            | 
ALIGN_BOTTOM            | 

