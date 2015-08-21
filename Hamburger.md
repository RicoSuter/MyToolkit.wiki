### Hamburger control for UWP (Universal App Platform)

- **Package:** MyToolkit.Extended
- **Platform:** UWP (Universal Windows Platform)

A hamburger control with **TopItems** and **BottomItems**, a pane with open/closed state and various other features.

We recommend to use the hamburger control with [[HamburgerFrameFactory]] and the [[MtFrame]] class. To instantiate the hamburger in the ordinary way (without navigation support), check out the following sample: 

	<controls:Hamburger>
		<controls:Hamburger.TopItems>
			<controls:HamburgerItem>
				<controls:HamburgerItem.Icon>
					<SymbolIcon Symbol="Account" />
				</controls:HamburgerItem.Icon>
				<controls:HamburgerItem.ContentIcon>
					<SymbolIcon Symbol="Account" />
				</controls:HamburgerItem.ContentIcon>
				<controls:HamburgerItem.Content>
					Account
				</controls:HamburgerItem.Content>
			</controls:HamburgerItem>
			<controls:SearchHamburgerItem />
		</controls:Hamburger.TopItems>
		<controls:Hamburger.BottomItems>
			<controls:HamburgerItem>
				<controls:HamburgerItem.Icon>
					<SymbolIcon Symbol="Admin" />
				</controls:HamburgerItem.Icon>
				<controls:HamburgerItem.ContentIcon>
					<SymbolIcon Symbol="Admin" />
				</controls:HamburgerItem.ContentIcon>
				<controls:HamburgerItem.Content>
					Admin
				</controls:HamburgerItem.Content>
			</controls:HamburgerItem>
		</controls:Hamburger.BottomItems>
	</controls:Hamburger>

Available hamburger item types: 

- HamburgerItem
- SearchHamburgerItem
- PageHamburgerItem