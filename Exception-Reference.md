<p align='center'>
    <img src='https://github.com/macglencoe/Schoology-Pro/blob/main/logo.png' alt='Logo'/>
</p>
<p align='center'>
    <b>Exception Reference</b>

[Return to Home](Home)

* ### StreamlitAPIException #1
```
   File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/script_runner.py", line 430, in _run_script
    exec(code, module.__dict__)
File "/app/schoology-pro/main.py", line 531, in <module>
    overviewpage()
File "/app/schoology-pro/main.py", line 99, in overviewpage
    display_perchart(m,period)
File "/app/schoology-pro/main.py", line 341, in display_perchart
    st.button(
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/elements/button.py", line 102, in button
    return self.dg._button(
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/elements/button.py", line 304, in _button
    check_session_state_rules(default_value=None, key=key, writes_allowed=False)
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/elements/utils.py", line 74, in check_session_state_rules
    raise StreamlitAPIException(
```
The most common exception, and easiest to solve. Happens after a user's session is recovered. All you need to do is press any button to refresh the page.

This is caused when a user's session is saved while a button is being pressed. 

Thus, when the session is recovered, that button's key is set to `True` before the button is actually loaded, which causes an error.