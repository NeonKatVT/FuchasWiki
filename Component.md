## Component
Note: this only apply if the component API is accessible
Methods:
- component.list([filter]) - Lists components with `filter` as component type. If not present, lists all components
- component.type(address) - Returns the type of the component with address `address`
- component.get(address) - Returns the full address from an abbreviated address, returns nil if not found
- component.isConnected(address) - Returns `true` if the component with address `address` is available
- component.isVirtual(address) - Returns `true` if the component with address `address` is virtual
- component.addVComponent(address, proxy) - Adds a virtual component
- component.removeVComponent(addr) - Removes a virtual component
- component.isAvailable(type) - Returns `true` if a component with type `type` is available
- component.getPrimary(type) - Returns the primary component, if not found, will be set to the first component in component.list(...)
- component.setPrimary(type, address) - Sets the primary component