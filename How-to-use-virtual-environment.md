在本机创建虚拟环境
0. pip install virtualenv

1. 下载并安装python3

2. 创建一个文件夹
*  mkdir course-api-testing
*  cd course-api-testing
*  which python3
*  virtualenv --python=${which python3} {虚拟环境}  例如：virtualenv --python=/usr/local/bin/python3 venv_pyapi_py3
3. 安装所需软件
* cd venv_pyapi_py3
*  pip install requests
*  pip freeze
4. 选择所设置的虚拟环境安装的软件
*  source venv_pyapi_py3/bin/activate

