### what a node can do
all public method should pass by node.
*    if web service accept a request,send it to node.node send to own cluster object if it is master node,or,send it to master node ,through transport method ,
*    if transport service accept a request,send it to node.node would judge if request is for slave node or master node,execute request if it is for slave node,send it to cluster if it is for cluster.
