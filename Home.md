Welcome to the pyduino_webapi wiki!

# Installation 

`
git clone https://github.com/ssoto/pyduino_webapi/ pyduino_webapi
cd pyduino_webapi
virtualenv ~/pyduino_webapi_env
source ~/pyduino_webapi_env/bin/activate
pip install ./requirements.txt
export FLASK_APP=pyduino
flask run
`