# class `RDDLib::docxv::CRDVLayoutDualH` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH}

```
class RDDLib::docxv::CRDVLayoutDualH
  : public RDDLib::docxv::CRDVLayout
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`CRDVLayoutDualH`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a85e39d7dac3a6cc13001e74c2758d6df)`(`[`SCALEMODE`](docs/wiki/SCALEMODE.md#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1afb07aa94ee49e4a04807f713393e43a6)` scale_mode,`[`ALIGNTYPE`](docs/wiki/ALIGNTYPE.md#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a5defaef0b2789f3ea8770321a7a21595)` align_type,bool rtol,const bool * vert_dual,int vert_dual_cnt,const bool * horz_dual,int horz_dual_cnt)` | 
`public inline virtual  `[`~CRDVLayoutDualH`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a115309ff59b80bd9bef493e8829ebf50)`()` | 
`public inline virtual int `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a836002840785e85ef05a3cacc61810b6)`(double vx,double vy)` | 
`public inline void `[`layout_ltor`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1aad45a27b3475eb977dcd0e02fb25c261)`(double scale,bool * para,int para_cnt)` | 
`public inline virtual void `[`vLayout`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a0494631024dadcddc5f003fcc3cfa804)`(double scale)` | 
`enum `[`SCALEMODE`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1afb07aa94ee49e4a04807f713393e43a6) | 
`enum `[`ALIGNTYPE`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a5defaef0b2789f3ea8770321a7a21595) | 

## Members

#### `public inline  `[`CRDVLayoutDualH`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a85e39d7dac3a6cc13001e74c2758d6df)`(`[`SCALEMODE`](docs/wiki/SCALEMODE.md#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1afb07aa94ee49e4a04807f713393e43a6)` scale_mode,`[`ALIGNTYPE`](docs/wiki/ALIGNTYPE.md#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a5defaef0b2789f3ea8770321a7a21595)` align_type,bool rtol,const bool * vert_dual,int vert_dual_cnt,const bool * horz_dual,int horz_dual_cnt)` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a85e39d7dac3a6cc13001e74c2758d6df}

#### `public inline virtual  `[`~CRDVLayoutDualH`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a115309ff59b80bd9bef493e8829ebf50)`()` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a115309ff59b80bd9bef493e8829ebf50}

#### `public inline virtual int `[`vGetPage`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a836002840785e85ef05a3cacc61810b6)`(double vx,double vy)` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a836002840785e85ef05a3cacc61810b6}

#### `public inline void `[`layout_ltor`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1aad45a27b3475eb977dcd0e02fb25c261)`(double scale,bool * para,int para_cnt)` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1aad45a27b3475eb977dcd0e02fb25c261}

#### `public inline virtual void `[`vLayout`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a0494631024dadcddc5f003fcc3cfa804)`(double scale)` {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a0494631024dadcddc5f003fcc3cfa804}

#### `enum `[`SCALEMODE`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1afb07aa94ee49e4a04807f713393e43a6) {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1afb07aa94ee49e4a04807f713393e43a6}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
SCALE_NONE            | 
SCALE_SAME_WIDTH            | 
SCALE_SAME_HEIGHT            | 
SCALE_FIT            | 

#### `enum `[`ALIGNTYPE`](#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a5defaef0b2789f3ea8770321a7a21595) {#classRDDLib_1_1docxv_1_1CRDVLayoutDualH_1a5defaef0b2789f3ea8770321a7a21595}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
ALIGN_CENTER            | 
ALIGN_TOP            | 
ALIGN_BOTTOM            | 

