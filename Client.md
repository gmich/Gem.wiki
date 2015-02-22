
## Client Setup

###Connect to a server

            var client = new Client { ServerName = "MyServer" , 
                                      IP = 127.0.0.1,
                                      Port = 14242,
                                      DebugListener = Console.Write };
            client.RunAsync();

###Network Outgoing Messages

        INetworkEvent sayEvent;

        void SetupNetworkEvent()
        {
            sayEvent = NetworkConfig["Default"]
                               .Send(MessageType.Data)
                               .HandleWith(this, x => new Action<string,string>(x.Say));
        }

        public void Say(string name, string message)
        {
            Console.WriteLine(String.Format("{0} : {1}",name,message);

            networkEvent.Send(name,message).
        }

###Abstract Network Message Flow

<img src="https://raw.githubusercontent.com/gmich/Gem/master/Gem/Content/Misc/aclient_messageflow.png" width="658" height="588" alt="Message Flow" title="Abstract Network Message Flow" hspace="10" align="left">  