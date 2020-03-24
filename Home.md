# Overview
This is a wrapper of the Beckhoff `TcAdsServer` base class, allowing the usage of middlewares to extend the server functionalities. 


# General usage
`namespace Poh.PLC.Beckhoff.ADS` 
The `Server` object is the go-to object to be instantiated in the main program. It converts the requests into the `AdsContext` object. The `AdsContext` is passed on to the middleware to be handled accordingly.

`Server _server = new Server(port, name);` 

`_server.Use(myMiddleware);`

`_server.Start();`    

# Middleware
`namespace Poh.PLC.Beckhoff.ADS.Extensions`

`class myMiddleware : MiddlewareBase { `

`  public override void Bubble(AdsContext context) { }`

`  public override bool Capture(AdsContext context) { `

` if (context.Request.Command == AdsCommand.Read && context.Request.IndexGroup == 0x1000) {`

`    context.Reponse.Error = Error.NoError;`

`    context.Response.Payload = new byte[] {0,1,2};`

`    return true; //To prevent further propagation down the middleware chain`

`}`

` return false: }`

`}`