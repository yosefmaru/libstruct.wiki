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
ls.analyzeWithQR() # need to call this before getting any of the matricies
m = ls.getStoichiometryMatrix()


print('get number of rows')
print(m.numRows())
print('get number of cols')
print(m.numCols())
print('get element at 0x0 corner')
print(m.get(0,0))
# convert the stoichiometry matrix to numpy
print('numpy result')
print(m.toNumpy())
# or just print it directly
print('print on libstruct matrix')
print(m)

print('Nr')
Nr = ls.getNrMatrix()
print(Nr)
```