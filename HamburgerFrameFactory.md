- **Package:** MyToolkit.Extended (2.4.1+)
- **Platform:** UWP (Universal Windows Platform)

The HamburgerFrameFactory is used to an UWP app based on the [[Hamburger]] control and the MyToolkit [[paging classes|Paging Overview]]. 

The following code shows how to replace the initial `App.xaml.cs` code: 

    sealed partial class App : MtApplication
    {
        private HamburgerFrameFactory _hamburgerFrameFactory;

        public App()
        {
            InitializeComponent();
        }

        public override Type StartPageType => typeof(MainPage);

        public override UIElement CreateWindowContentElement()
        {
            _hamburgerFrameFactory = new HamburgerFrameFactory();
            _hamburgerFrameFactory.Hamburger.Header = new HamburgerHeader();
            _hamburgerFrameFactory.Hamburger.TopItems = new ObservableCollection<HamburgerItem>
            {
                new PageHamburgerItem
                {
                    Content = "Home",
                    ContentIcon = new SymbolIcon(Symbol.Home),
                    Icon = new SymbolIcon(Symbol.Home),
                    PageType = typeof(MainPage)
                },
                new SearchHamburgerItem(),
                new PageHamburgerItem
                {
                    Content = "Movie",
                    ContentIcon = new SymbolIcon(Symbol.Video),
                    Icon = new SymbolIcon(Symbol.Video),
                    PageType = typeof(MoviePage)
                }
            };
            _hamburgerFrameFactory.Hamburger.BottomItems = new ObservableCollection<HamburgerItem>
            {
                new PageHamburgerItem
                {
                    Content = "Settings",
                    ContentIcon = new SymbolIcon(Symbol.Setting),
                    Icon = new SymbolIcon(Symbol.Setting),
                    PageType = typeof(SettingsPage)
                }
            };
            return _hamburgerFrameFactory.Hamburger;
        }

        public override MtFrame GetFrame(UIElement windowContentElement)
        {
            return _hamburgerFrameFactory.Frame;
        }
    }

Check out the [SampleUwpApp](https://github.com/MyToolkit/MyToolkit/tree/master/src/SampleUwpApp) project for a complete sample.