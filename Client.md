
## Client Setup

###Connect to a server

         var client = new GemClient( Profile: "GemChat"
                                     ServerName: "GemServer" , 
                                     IP: "127.0.0.1",
                                     Port: 14242);

         client.RunAsync(() => new ConnectionApprovalMessage
                                   { 
                                       Message = "Incoming client",
                                       Sender = "Example",
                                       Password = "1234" 
                                   });


###Execute a console command

         //The commands' output
         GemNetworkDebugger.Echo = Console.WriteLine;

         string command = "echo This is a test";
         client.SendCommand(commmand);


###Network Outgoing Messages

        INetworkEvent sayEvent;

        void SetupNetworkEvent()
        {
           sayEvent = GemClient.Profile("GemChat")
                     .CreateNetworkEvent
                     .HandleWith(this, x => new Action<string,string>(x.Say));
        }

        public void Say(string name, string message)
        {
            Console.WriteLine(String.Format("{0} : {1}",name,message);

            sayEvent.Send(name,message).
        }

###Abstract Network Message Flow

<img src="https://raw.githubusercontent.com/gmich/Gem/master/Gem.Engine/Content/Misc/aclient_messageflow.png" width="658" height="588" alt="Message Flow" title="Abstract Network Message Flow" hspace="10" align="left">  