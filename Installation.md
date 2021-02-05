## Clone the repository/repositories

NDL-VuFind is a dependency of the component library. A working installation of NDL-VuFind is not required.

The recommended setup is to have NDL-VuFind and the component library side by side in a shared parent directory.

If you have not already previously done so, first clone the NDL-VuFind repository:

```sh
git clone https://github.com/NatLibFi/NDL-VuFind2.git
```

Then clone the component library repository:

```sh
git clone https://github.com/NatLibFi/NDL-VuFind-ui-components.git
```

## Integrate with NDL-VuFind2-Vagrant (if required)

If you are using [NDL-VuFind2-Vagrant](https://github.com/NatLibFi/NDL-VuFind2-Vagrant), you need to modify the `Vagrantfile` so that the component library is also added as a synced folder inside the virtual machine.

Add the following row after the main synced folder definition, adjusting the paths if required:

```ruby
ubuntu.vm.synced_folder "../NDL-VuFind-ui-components", "/NDL-VuFind-ui-components", type: "nfs"
```

You then need to reload your Vagrant instance if it is already running.

## Create an `.env` file

The project requires an `.env` file. Start by making a copy of the example file:

```sh
cd NDL-VuFind-ui-components
cp .env.example .env
```

The copied example file should work without modifications if you have NDL-VuFind and the component library in the same parent directory. If you have a different setup you should adjust the paths accordingly.

## Install dependencies

In the project root folder, type:

```sh
npm install
```
