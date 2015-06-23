# Notes

## Unit testing AJAX calls

Forms and links resolve their URLs. For example in `<form action="/foo">…</form>` the URL (from `form.action`) becomes `http://localhost/foo` or `file:///foo` depending on how you load 
the HTML page. 

This is important when setting up Mockjax, otherwise the grunt task/QUnit will time out due to a fatal connection error.