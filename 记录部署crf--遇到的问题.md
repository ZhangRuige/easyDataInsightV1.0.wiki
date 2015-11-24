1.安装时需要有gcc,g++;   

2.如果make install后使用crf_learn报错如下：   

error while loading shared libraries: libcrfpp.so.0:   

需要手动将CRF++-0.54/.lib/libcrfpp.so.0复制到/usr/lib下。   

3.若在crf_test -m moedl testfiles >> resulte.data后cat resulte.data显示结果不对，   
需要用vi或less打开查看，目前尚不清楚原因，cat不能正常显示该结果。