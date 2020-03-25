
# 路由的原理  
`
Router struct {
        tree   *node
        routes map[string]*Route
        echo   *Echo
    }
    node struct {
        kind          kind
        label         byte
        prefix        string
        parent        *node
        children      children
        ppath         string
        pnames        []string
        methodHandler *methodHandler
    }
`
# 中间件的原理  

# 如何使用路由  

# 如何使用中间件  