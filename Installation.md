## Clone the repository/repositories

VuFind is a dependency of the component library. A working installation of VuFind is not required.

The recommended setup is to have VuFind and the component library side by side in a shared parent directory.

If you have not already previously done so, first clone the VuFind repository:

```sh
git clone https://github.com/NatLibFi/NDL-VuFind2.git
```

Then clone the component library repository:

```sh
git clone https://github.com/NatLibFi/finna-ui-components.git
```

## Integrate with VuFind2-Vagrant (if required)

If you are using [VuFind2-Vagrant](https://github.com/NatLibFi/VuFind2-Vagrant), you need to modify the `Vagrantfile` so that the component library is also added as a synced folder inside the virtual machine.

Add the following row after the main synced folder definition, adjusting the paths if required:

```ruby
ubuntu.vm.synced_folder "../finna-ui-components", "/finna-ui-components", type: "nfs"
```

You then need to reload your Vagrant instance if it is already running.

## Install dependencies

In the project root folder, type:

```sh
npm install
```
