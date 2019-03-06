Building FastoTV
==================

Clone sources:
-------------
`git clone https://github.com/fastogt/fastotv`<br>
`cd fastotv`<br>
`git submodule update --init --recursive`<br>
`cd build`<br>

Install FastoGT python scripts:
-------------
`git clone https://github.com/fastogt/pyfastogt`<br>
`cd pyfastogt`<br>
`python3 setup.py install`<br>
`cd ../`<br>
`rm -rf pyfastogt`<br>

Build enviroment:
-------------
`python3 build_env.py`<br>

Build solution:
-------------
From build folder execute next:<br>
`python3 build.py .. anonim_variables`