<p align='center'>
    <img src='https://github.com/macglencoe/Schoology-Pro/blob/main/logo.png' alt='Logo'/>
</p>
<p align='center'>
    <b>Exception Reference</b>

[Return to Home](Home)

* ### UnauthorizedCacheToken
```
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/script_runner.py", line 430, in _run_script
    exec(code, module.__dict__)
File "/app/schoology-pro/main.py", line 823, in <module>
    login()
File "/app/schoology-pro/main.py", line 81, in login
    oldstate = scdata.get_userstate(st.session_state)
File "/app/schoology-pro/schoologydata.py", line 419, in get_userstate
    raise UnauthorizedCacheToken('Unauthorized token was retrieved from a browser-cached login attempt.')
```
This means that you've tried to log in previously and it either failed or was unauthorized, and the token was cached on your browser.
In order to solve this, clear the cache for the Streamlit website in your browser settings.

* ### InvalidQueryParamCourse *or* InvalidQueryParamPeriod
```
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/script_runner.py", line 430, in _run_script
    exec(code, module.__dict__)
File "/app/schoology-pro/main.py", line 844, in <module>
    raise exceptions.InvalidQueryParamPeriod(per_id)
```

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

* ### HTTPError #1
```
File "/home/appuser/venv/lib/python3.8/site-packages/streamlit/script_runner.py", line 430, in _run_script
    exec(code, module.__dict__)
File "/app/schoology-pro/main.py", line 576, in <module>
    overviewpage()
File "/app/schoology-pro/main.py", line 69, in overviewpage
    matches = scdata.loadcourse(st.session_state)
File "/app/schoology-pro/schoologydata.py", line 108, in loadcourse
    coursetitle = sc.get_section(c['section_id'])['section_title']
File "/home/appuser/venv/lib/python3.8/site-packages/schoolopy/main.py", line 275, in get_section
    return Section(self._get('sections/%s' % section_id))
File "/home/appuser/venv/lib/python3.8/site-packages/schoolopy/main.py", line 35, in _get
    response.raise_for_status()
File "/home/appuser/.conda/lib/python3.7/site-packages/requests/models.py", line 960, in raise_for_status
    raise HTTPError(http_error_msg, response=self)
```
This is just a bad HTTP request. Try the action again, and it should work. 