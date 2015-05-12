Gem Gui is a customizable Gui engine for rendering controls in MonoGame.

## Controls

You can create controls via the GemGui(Game game) instance

       var gui = new GemGui(this);
       var button = gui.Button(int x, int y, int sizeX, int sizeY, Style style);

Each control implements the abstract class AControl which has the following properties and methods

      Rendering.Sprite Sprite { get; set; }
      IText Text { get; set; }
      ViewEvents Events { get; set; }
      RenderParameters RenderParameters { get; set; }
      IRenderStyle Style { get; set; }
      Settings.Options Options { get; set; }
      Region Region { get; set; }
      Padding Padding { get; set; }   

      virtual void Align(Region viewPort)
      virtual void Update(double deltaTime)
      virtual void Render(SpriteBatch batch, RenderTemplate template)

      IDisposable AddTransformation(ITransformation transformation)


### Customize the control's style

     The control's style is controlled by the IRenderStyle instance.

     public interface IRenderStyle
     {
        void Focus(AControl styeControl);
        void Default(AControl styeControl);
        void Hover(AControl styeControl);
        void Clicked(AControl styeControl);

        void Render(SpriteBatch batch);
     }

You can define your own style by implementing the IRenderStyle interface, or by using the already defined ones: TransparentControlStyle() and NoStyle().

The TransparentControlStyle changes the control's alpha channel when an event is fired.
By changing the TransparentControlStyle's properties you can make your own effect.

        [DefaultValue(1.0f)]
        public float FocusAlpha { get; set; }
        [DefaultValue(0.8f)]
        public float HoverAlpha { get; set; }
        [DefaultValue(0.6f)]
        public float DefaultAlpha { get; set; }
        [DefaultValue(4.0f)]
        public float AlphaLerpStep { get; set; }

###Transform a control

You can easily transform a control (region render parameters) by adding an intance of ITransformation.

     IDisposable AddTransformation(ITransformation transformation)

The disposable holds the reference to the list and the current transformation. Disposing it causes the effect to stop.

There are two predefined transformations. 

The PredicateTransformation is instantiated with a predicate that causes the transformation to expire and an action that performs the actual transformation.

      public PredicateTransformation(Predicate<AControl> expirationPredicate, 
                                     Action<double, AControl> transformer)


The TimedTransformation is instantiated with a value that indicates how long the transformation occurs in seconds before it expires and an action that performs the actual transformation.

        public TimedTransformation(double duration, Action<double, AControl> transformer)

## Layout


The controls can be assigned into layout groups

      var listGroup = GemGui.Groups.ListGroup
      listGroup.Assign(buttonOk,buttonCancel)

**Available Groups**

      ListLayout(Orientation orientation)
      LinearLayout
      GridLayout

##Events

Events respond to touch / mouse and keyboard. It is decided by the AggregationContext according to the hardware settings.

        event GotFocus;
        event LostFocus;
        event Clicked;
        event GotMouseCapture;
        event LostMouseCapture;

##Options

        bool Visible
        bool FocusEnabled
        bool Enabled
        bool HoverEnabled
        
##Styles

A style has render style parameters an instance of ABatchDrawable which renders using spriteBatch and render instructions upon multiple events

**Render Style Parameters**

        float Transparency 
        Vector2 Scale
        float Rotation
        Color Color
        SpriteEffects SpriteEffect


**Predefined Styles**
  
      myButton.Style = StyleFactory.ButtonDefault;

**Add a custom style**

     StyleFactory.Add("CustomStyle", 
                      new RenderStyleParameters(),
                      DrawStyle.Detailed,
                      (element,style)=> {
                          element.GotFocus +=
                          (element,args) => style.Transparency = 1.0f;
                          element.LostFocus += 
                          (element,args) => style.Transparency = 0.5f;
                      });
     myButton.Style = StyleFactory["CustomStyle"];


##Example

    var myLabel = GemGui.Label(font: FontContainer["Segoe_10"],
                               x: 10,
                               y: 10,
                               sizeX: 100,
                               sizeY: 30,
                               text: "Hello");
    myLabel.VerticalAlignment = VerticalAlignment.Center;
    
    var myButton = GemGui.Button(x: 10,
                                 y: 50,
                                 sizeX: 50,
                                 sizeY: 50);

    myButton.FluentBuild
            .Style(StyleFactory.ButtonDefault)
            .Text("Click me")
            .TextColor(Color.Red)
            .BackgroundColor(Color.White)
            .OnClick((element,args) => Log.Info("i clicked my button"));

    var group = GemGui.Groups.GridLayout;
    group.Assign(myLabel,myButton);