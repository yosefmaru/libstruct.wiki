# To generate the SWIG wrapper, run:
```
C:\Users\yosef\Downloads\swigwin-2.0.12\swigwin-2.0.12\swig.exe -python -c++ -module structural -DBEGIN_C_DECLS -DEND_C_DECLS -DLIB_EXTERN -I../LibStructural/include -I../LibLA/include -cpperraswarn -outdir python -o libstructural_wrap_python.cpp libstructural.i
```
from the `C:\Users\yosef\Documents\Visual Studio 2017\Projects\libstruct\SWIG` directory.

# To run the analysis

```python
import structural
ls = structural.LibStructural.getInstance()
ls.loadSBMLFromFile(r"C:\Users\yosef\Documents\Visual Studio 2017\Projects\structMain\sbml_test_models\model_1.xml")
ls.analyzeWithQR()
m = ls.getStoichiometryMatrix()
```