`main.py` checks the environment when it runs and substitutes mocks for the Bear, Servo, and AudioPlayer libraries. This will allow you to run the server locally. I utilized this primarily when I was developing the web ui and socketio implementation.

Iirc, here's what you'll need to run it locally on a Mac (Note: I'm running Big Sur):
(assuming you have python 3 installed and mapped to `python`)
`pip install aiohttp`
`pip install socketio`

Should just run with:
`python main.py`

Note: local dev capability was just something I interjected to make my life easier, so it's 'iffy' at best ;)