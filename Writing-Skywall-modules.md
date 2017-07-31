#### Table of contents

 * [Writing a module](#writing-a-module)
    * [Module backend](#module-backend)
       * [Settings](#settings)
       * [Commands](#commands)
       * [Server and client actions](#server-and-client-actions)
       * [Reports](#reports)
       * [Database models](#database-models)
       * [API endpoints](#api-endpoints)
       * [Signals](#signals)
    * [Module frontend](#module-frontend)
       * [Actions and signals](#actions-and-signals)
       * [Reducers](#reducers)
       * [Components and overlays](#components-and-overlays)
       * [Router](#router)
 * [Extending the core](#extending-the-core)
    * [Backend signals reference](#backend-signals-reference)
    * [Frontend signals reference](#frontend-signals-reference)
    * [Components overlays reference](#components-overlays-reference)
 * [Extending iptables module](#extending-iptables-module)
    * [Backend signals reference](#backend-signals-reference-1)
    * [Frontend signals reference](#frontend-signals-reference-1)
    * [Components overlays reference](#components-overlays-reference-1)


## Writing a module<!-- {{{ -->

To simplify writing a new Skywall module, start with
[skywall-example](https://github.com/SkyPicker/skywall-example) which contains a simple working module skeleton.

<!-- }}} -->

### Module backend

#### Settings<!-- {{{ -->

Skywall core defines several core settings the user may use to configure his installation. Settings may
be configured using `skywall set` and `skywall unset` commands, manually editing `config.yaml` or by passing them
as environment variables. All available settings may be listed with `skywall set --help`.

A module may define its own settings. To define a setting inherit [`AbstractSetting`](#class-abstractsetting) or
one of its subclasses and register it with [`register_setting`](#def-register_settingsetting).

*Example:*

```python
@register_setting
class DryRunSetting(BooleanSetting):
    name = 'iptables.dryrun'
    help = "Don't change any iptables rules, just pretend changing them (Default: False)"

    def default(self):
        return False
```

##### `class AbstractSetting`

To define a setting use directly [`AbstractSetting`](#class-abstractsetting) class or one of its subclasses
described below.

 * **name**: Static property defining the setting name. Must be a dot separated list of identifiers, e.q.
   `iptables.dryrun`. To prevent collisions between modules all module settings should be prefixed with the module
   name. The property is required. The `config.yaml` file groups settings with the same prefix together. Note that
   when passing the setting as an environment variable, all dots are replaced with `_` and the settings name is
   prefixed with `skywall_`, e.g. `iptables.dryrun` becomes `skywall_iptables_dryrun`.

 * **help**: Static property defining the setting help text. It must be a simple string. The help text will be
   shown with `skywall set --help` command. The property is required.

 * **add_argument_params(self)**: Method to add additional argumets to `argparse` method `add_argument` for this
   setting. For instance you may use it to limit available choices with:

   ```python
   def add_argument_params(self):
       return dict(choices=['foo', 'bar'])
   ```

 * **default(self)**: Method to return the default value for the settings. The default value will be used unless
   the value is specified in `config.yaml` or passed as an environment variable.

 * **coerce(self, old_value, value)**: Method to convert a string `value` passed to `skywall set` or by an environment
   variable to python value. You may use this method to convert values to numbers, booleans or even to some more
   complicated structures. The `old_value` will contain the current setting value stored in `config.yaml` if
   changing it with `skywall set`.

 * **validate(self, value, mode)**: Method to validate the configured `value` for the setting. You may use it to
   validate if all required settings are configured or if they have valid values. Thw validation should raise
   `ValueError` if the `value` is not valid. The validation will be execured right before running `skywall server`
   or `skywall client` commands. It won't be executed with other commands. The `mode` will contain `SERVER_MODE` or
   `CLIENT_MODE` whether running the application server or client.


##### `class IntegerSetting(AbstractSetting)`

Use [`IntegerSetting`](#class-integersettingabstractsetting) class as a base for integer settings. Its value will
be coerced to an integer or an `ValueError` will be raised.


##### `class BooleanSetting(AbstractSetting)`

Use [`BooleanSetting`](#class-booleansettingabstractsetting) class as a base for boolean settings. Its value will
be coerced to a boolean or an `ValueError` will be raised. Allowed values are `yes`, `no`, `true` and `false` with
case insensitive comparision.


##### `class ListSetting(AbstractSetting)`

Use [`ListSetting`](#class-listsettingabstractsetting) class as a base for list settings. Its value will be coerced
to a comma separated list of strings. All given strings will be added to the current setting value stored in
`config.yaml`. To remove a value from the list, prefix the value with `~`.

For instance, `skywall set --modules moo,~foo,goo` will add `moo` and `goo` to the list of enabled modules and
remove `foo` from it.


##### `class IdentifierListSetting(ListSetting)`

Similar to [`ListSetting`](#class-listsettingabstractsetting) class, but it will also validate all comma separated
strings are valid python identifiers. Otherwise it will raise `ValueError`.


##### `def register_setting(setting)`

Use [`register_setting`](#def-register_settingsetting) function to register a declared `setting` class. The
`setting` must be a subclass of [`AbstractSetting`](#class-abstractsetting).

<!-- }}} -->

#### Commands<!-- {{{ -->

Skywall core defines several core commands the user may use to interact with the app by commandline. All available
commands may be listed with `skywall --help`.

A module may define its own commands. To define a command inherit [`AbstractCommand`](#class-abstractcommand) class
and register it with [`register_command`](#def-register_commandcommand).

*Example:*

```python
@register_command
class ExampleCommand(AbstractCommand):
    name = 'example-echo'
    help = 'Example Skywall module command'
    before_run = Signal('ExampleCommand.before_run')
    after_run = Signal('ExampleCommand.after_run')

    @staticmethod
    def arguments(parser):
        parser.add_argument('names', metavar='names', nargs='+', help='Names to print')

    def run(self, args):
        print('This is example Skywall module command:', args.names)
```


##### `class AbstractCommand`

 * **name**: Static property defining the command name. The name should contain only alphanumerical characters,
   dots, underscores and dashes. To prevent collisions between modules all module commands should be prefixed with
   the module name. The property is required.

 * **help**: Static property defining the command help text. It must be a simple string. The help text will be
   shown with `skywall --help` command. The property is required.

 * **before_run**/**after_run**: Static property defining a signal that will be emited before/after running the
   command. It must be an instance of `Signal`.

 * **def arguments(parser)**: Static method to add argumets to the command. To add argumets use `parser.add_argument`
   method of `argparse`. By default the command has no arguments.

 * **def run(self, args)**: Method to run the command. It will be passed `args` parsed with `argparse` as defined
   with `arguments` method.


##### `def register_command(command)`

Use [`register_command`](#def-register_commandcommand) function to register a declared `command` class.
The `command` must be a subclass of [`AbstractCommand`](#class-abstractcommand).

<!-- }}} -->

#### Server and client actions<!-- {{{ -->

The server and the clients comunitate with each other using actions. Actions sent by the server to a client are
client actions. Similarly, actions sent by a client to the server are server actions.

Skywall core defines several core actions. A module may define its own actions. To define a client action inherit
[`AbstractClientAction`](#class-abstractclientaction) class and register it with
[`register_client_action`](#def-register_client_actionaction). To define a server action inherit
[`AbstractServerAction`](#class-abstractserveraction) class and register it with
[`register_server_action`](#def-register_server_actionaction).

*Example:*

```python
@register_client_action
class PingClientAction(AbstractClientAction):
    name = 'example-ping'
    before_send = Signal('PingClientAction.before_send')
    after_send = Signal('PingClientAction.after_send')
    before_receive = Signal('PingClientAction.before_receive')
    after_receive = Signal('PingClientAction.after_receive')
    after_confirm = Signal('PingClientAction.after_confirm')

    def execute(self, client):
        print('PingClientAction', self.payload)

@register_server_action
class PongServerAction(AbstractServerAction):
    name = 'example-pong'
    before_send = Signal('PongServerAction.before_send')
    after_send = Signal('PongServerAction.after_send')
    before_receive = Signal('PongServerAction.before_receive')
    after_receive = Signal('PongServerAction.after_receive')
    after_confirm = Signal('PongServerAction.after_confirm')

    def execute(self, connection):
        print('PongServerAction', self.payload)
```

##### `class AbstractClientAction`

 * **name**: Static property defining the action name. The name should contain only alphanumerical characters,
   dots, underscores and dashes. To prevent collisions between modules all module actions should be prefixed with
   the module name. The property is required.

 * **before_send**/**after_send**: Static property defining a signal that will be emited on the **server**
   before/after sending the action to the client. It must be an instance of `Signal`.

 * **before_receive**/**after_receive**: Static property defining a signal that will be emited on the **client**
   before/after receiving and processing the action from the server. It must be an instance of `Signal`.

 * **after_confirm**: Static property defining a signal that will be emited on the **server** after receiving
   a confirmation from the client that they received and processed the action. It must be an instance of `Signal`.

 * **def execute(self, client):**: Method that will be execured on the **client** upon receiving the action. The
   `client` will contain a reference to `WebsocketClient` instance that received the action. The action payload may
   be accessed with `self.payload` and the unique action id with `self.action_id`..


##### `class AbstractServerAction`

 * **name**: Static property defining the action name. The name should contain only alphanumerical characters,
   dots, underscores and dashes. To prevent collisions between modules all module actions should be prefixed with
   the module name. The property is required.

 * **before_send**/**after_send**: Static property defining a signal that will be emited on the **client**
   before/after sending the action to the server. It must be an instance of `Signal`.

 * **before_receive**/**after_receive**: Static property defining a signal that will be emited on the **server**
   before/after receiving and processing the action from the client. It must be an instance of `Signal`.

 * **after_confirm**: Static property defining a signal that will be emited on the **client** after receiving
   a confirmation from the server that they received and processed the action. It must be an instance of `Signal`.

 * **def execute(self, connection)**: Method that will be execured on the **server** upon receiving the action.
   The `connection` will contain a reference to server `WebsocketConnection` instance that received the action. The
   action payload may be accessed with `self.payload` and the unique action id with `self.action_id`..


##### `def register_client_action(action)`

Use [`register_client_action`](#def-register_client_actionaction) function to register a declared client `action` class.
The `action` must be a subclass of [`AbstractClientAction`](#class-abstractclientaction).

##### `def register_server_action(action)`

Use [`register_server_action`](#def-register_server_actionaction) function to register a declared server `action` class.
The `action` must be a subclass of [`AbstractServerAction`](#class-abstractserveraction).


<!-- }}} -->

#### Reports<!-- {{{ -->

The clients collect and send reports to the server every few minutes. The reports frequency is defined by
`client.reports.frequency` setting.

Skywall core defines several core reports. A module may define and send additional reports. To define a report
inherit [`AbstractReport`](#class-abstractreport) class and register it with
[`register_report`](#def-register_reportreport).

*Example:*

```python
@register_report
class HostnameReport(AbstractReport):
    name = 'hostname'
    label = 'Hostname'

    def collect(self):
        return socket.gethostname()
```

##### `class AbstractReport`

 * **name**: Static property defining the report name. The name should contain only alphanumerical characters,
   dots, underscores and dashes. To prevent collisions between modules all module reports should be prefixed with
   the module name. The property is required.

 * **label**: Static property defining human readable report name. The label will be used in GUI. The property is
   required.

 * **def collect(self)**: Method that will be periodically executed every several minutes on the **client** to
   collect the report. The method must return a string value to be sent to the server.


##### `def register_report(report)`

Use [`register_report`](#def-register_reportreport) function to register a declared `report`. The `report` must be
a subclass of [`AbstractReport`](#class-abstractreport).

<!-- }}} -->

#### Database models<!-- {{{ -->

Skywall core defines DB models using `sqlalchemy`. A module may define its own models. To define a model inherit
`Model` class from `skywall.core.database` and make sure imported from the module main `__init__.py`. It will
register with `sqlalchemy` autimatically.

To prevent collisions between modules all module models and their DB table name should be prefixed with the module
name.

<!-- }}} -->

#### API endpoints<!-- {{{ -->

Skywall core runs a webserver that serve the frontend and several API endpoints.
A module may define its own API endpoints.
To define an API endpoint create an async function and register it with
[`register_api`].

##### `def register_api(method, path, before_call, after_call)`

 * **method**: HTTP method, e.g. `GET` or `POST`.

 * **path**: HTTP path for the endpoint. To prevent collisions between modules all module endpoints should be
   prefixed with the module name.

 * **before_call**/**after_call**: Signals that will be emited before/after handling a request.

 * The function works as a decorator that expects an async function. The async function will be called to handle
   all HTTP requests to the given path using the given method. The async function will be given a single argument
   with `aiohttp` request object and is expected to return `aiohttp` response object. The async function must have
   defined a docstring containing swagger definition for the endpoint.

<!-- }}} -->

#### Signals<!-- {{{ -->

In order to make Skywall extensible, Skywall core emits various signals before and after each important operation.
Similarly, all Skywall modules should define and emit custom signals before and after each important operation that
some other modules may want to listen to.

To define a new signal create an instance of `Signal` class from `skywall.core.signals`.

<!-- }}} -->

### Module frontend

#### Actions and signals<!-- {{{ -->

Define your module actions as usual Redux actions with one exception. To make your module extensible emit a signal
before and after handling the action, to allow third party modules to dispatch additional actions of their own if
needed.

*Example:* your module action

```javascript
export const beforeRuleAdd = new Signal('beforeRuleAdd')
export const afterRuleAdd = new Signal('afterRuleAdd')

export const ruleAdd = (data) => (dispatch) => {
  beforeRuleAdd.emit({data, dispatch})
  dispatch(fetchingStart('iptablesRuleAdd'))
  return api('POST', routes.API_RULE_ADD, {data})
    .then(async (data) => {
      await dispatch(getRulesets())
      dispatch(fetchingStop('iptablesRuleAdd'))
      dispatch(alertsRemove('iptablesRuleAdd'))
      afterRuleAdd.emit({ok: true, data, dispatch})
      return {ok: true}
    })
    .catch((err) => {
      dispatch(fetchingStop('iptablesRuleAdd'))
      dispatch(alertsError('iptablesRuleAdd', 'Rule add failed', err))
      dispatch(getRulesets())
      afterRuleAdd.emit({ok: false, dispatch})
      return {ok: false}
    })
}
```

*Example:* third party module listener

```javascript
beforeRuleAdd.connect(({data, dispatch}) => {
  dispatch(thirdPartyAction())
})
```

<!-- }}} -->

#### Reducers<!-- {{{ -->

Define your module reducers as usual Redux reducers and register them with `registerReducers` function defined in
`skywall/frontend/utils/reducers`. The function expects a single object argument with defined reducers. The frotend
core will collect reducers from all modules and then pass them to Redux. To prevent collisions between modules all
module reducers should be prefixed with the module name.

*Example:*

```javascript
registerReducers({
  iptablesRulesets,
})
```

<!-- }}} -->

#### Components and overlays<!-- {{{ -->

Define your module components as usual React components with one exception. To make your components extensible
decorate them with `applyOverlays` high order component. The `applyOverlays` HOC must be applied directly to your
vanilla component before aplying `connect` from `react-redux`or any other HOCs, because `applyOverlays` need to
directly access results of your component `render` method.

HOC `applyOverlays` will allow other modules to extend your components. Similarly your module may extend components
defined in Skywall core. To extend an existing component register an overlay for it using `registerOverlay`.

*Example:* your module component
```javascript
export class ExampleComponent extends React.Component {
  render() {
    return (
      <div>
        <Nav>
          <p>Example</p>
        </Nav>
      </div>
    )
  }
}

export default compose(
  applyOverlays,
)(ExampleComponent)
```

*Example:* third party module overlay

```javascript
registerOverlay(ExampleComponent, (rendered) => {
  return findElements(rendered, [Nav], (node) => {
    return appendChildren(node, [
      <p key="overlay">Overlay</p>,
    ])
  })
})
```

<!-- }}} -->

#### Router<!-- {{{ -->

React router is just a component therefore a module can extend it by a simple overlay:

```javascript
import {RouterComponent} from 'skywall/frontend/components/Router'

registerOverlay(RouterComponent, (rendered) => {
  return traverse(rendered, (node, path, traverseIn) => {
    if (isElement(node) && node.props.component === WithMenu) {
      return appendChildren(node, [
        <Route key="example" path={routes.EXAMPLE} component={Example} />,
      ])
    }
    return traverseIn(node, path)
  })
})
```

<!-- }}} -->

## Extending the core

### Backend signals reference<!-- {{{ -->

Signals defined in `skywall/core/*`

 * `before_command_run`
 * `after_command_run`
 * `before_database_connect`
 * `after_database_connect`
 * `before_config_load`
 * `after_config_load`
 * `before_config_save`
 * `after_config_save`
 * `before_api_call`
 * `after_api_call`
 * `before_server_start`
 * `after_server_start`
 * `before_server_stop`
 * `after_server_stop`
 * `before_server_connection_open`
 * `after_server_connection_open`
 * `before_server_connection_close`
 * `after_server_connection_close`
 * `after_server_connection_ended`
 * `before_client_action_send`
 * `after_client_action_send`
 * `after_client_action_confirm`
 * `before_server_action_receive`
 * `after_server_action_receive`
 * `before_client_start`
 * `after_client_start`
 * `before_client_stop`
 * `after_client_stop`
 * `before_client_action_receive`
 * `after_client_action_receive`
 * `before_server_action_send`
 * `after_server_action_send`
 * `after_server_action_confirm`
 * `before_report_collect`
 * `after_report_collect`

Signals defined in `skywall/commands/*`

 * `GetCommand.before_run`
 * `GetCommand.after_run`
 * `SetCommand.before_run`
 * `SetCommand.after_run`
 * `UnsetCommand.before_run`
 * `UnsetCommand.after_run`
 * `InstallCommand.before_run`
 * `InstallCommand.after_run`
 * `BuildCommand.before_run`
 * `BuildCommand.after_run`
 * `ServerCommand.before_run`
 * `ServerCommand.after_run`
 * `ClientCommand.before_run`
 * `ClientCommand.after_run`

Signals defined in `skywall/models/*`

 * `before_client_create`
 * `after_client_create`
 * `before_client_update`
 * `after_client_update`
 * `before_group_create`
 * `after_group_create`
 * `before_group_update`
 * `after_group_update`
 * `before_group_delete`
 * `after_group_delete`
 * `before_connection_create`
 * `after_connection_create`
 * `before_connection_update`
 * `after_connection_update`
 * `before_report_create`
 * `after_report_create`
 * `before_report_value_create`
 * `after_report_value_create`

Signals defined in `skywall/actions/*`

 * `SaveLabelServerAction.before_send`
 * `SaveLabelServerAction.after_send`
 * `SaveLabelServerAction.before_receive`
 * `SaveLabelServerAction.after_receive`
 * `SaveLabelServerAction.after_confirm`
 * `SetLabelClientAction.before_send`
 * `SetLabelClientAction.after_send`
 * `SetLabelClientAction.before_receive`
 * `SetLabelClientAction.after_receive`
 * `SetLabelClientAction.after_confirm`
 * `SaveReportServerAction.before_send`
 * `SaveReportServerAction.after_send`
 * `SaveReportServerAction.before_receive`
 * `SaveReportServerAction.after_receive`
 * `SaveReportServerAction.after_confirm`
 * `SetIdClientAction.before_send`
 * `SetIdClientAction.after_send`
 * `SetIdClientAction.before_receive`
 * `SetIdClientAction.after_receive`
 * `SetIdClientAction.after_confirm`

Signals defined in `skywall/api/*`

 * `before_update_group`
 * `after_update_group`
 * `before_update_client`
 * `after_update_client`
 * `before_delete_group`
 * `after_delete_group`
 * `before_get_clients`
 * `after_get_clients`
 * `before_add_group`
 * `after_add_group`

<!-- }}} -->

### Frontend signals reference<!-- {{{ -->

 * `beforeGetClients`
 * `afterGetClients`
 * `beforeClientUpdate`
 * `afterClientUpdate`
 * `beforeGroupAdd`
 * `afterGroupAdd`
 * `beforeGroupUpdate`
 * `afterGroupUpdate`
 * `beforeGroupDelete`
 * `afterGroupDelete`

<!-- }}} -->

### Components overlays reference<!-- {{{ -->

 * `AlertsComponent`
 * `AppComponent`
 * `ClientDetailComponent`
 * `ClientDetailFormComponent`
 * `ClientListComponent`
 * `ClientListTableComponent`
 * `DashboardComponent`
 * `GroupAddComponent`
 * `GroupAddFormComponent`
 * `GroupDefaultComponent`
 * `GroupDefaultFormComponent`
 * `GroupDetailClientTableComponent`
 * `GroupDetailComponent`
 * `GroupDetailFormComponent`
 * `GroupListComponent`
 * `GroupListTableComponent`
 * `HeaderComponent`
 * `MenuComponent`
 * `NotFoundComponent`
 * `RouterComponent`
 * `WithMenuComponent`

<!-- }}} -->

## Extending iptables module

### Backend signals reference<!-- {{{ -->

Signals defined in `skywall_iptables/models/*`

 * `before_ruleset_create`
 * `after_ruleset_create`
 * `before_ruleset_update`
 * `after_ruleset_update`
 * `before_rule_create`
 * `after_rule_create`
 * `before_rule_update`
 * `after_rule_update`
 * `before_rule_move`
 * `after_rule_move`
 * `before_rule_delete`
 * `after_rule_delete`

Signals defined in `skywall_iptables/actions/*`

 * `ApplyRulesClientAction.before_send`
 * `ApplyRulesClientAction.after_send`
 * `ApplyRulesClientAction.before_receive`
 * `ApplyRulesClientAction.after_receive`
 * `ApplyRulesClientAction.after_confirm`

Signals defined in `skywall_iptables/api/*`

 * `before_move_rule`
 * `after_move_rule`
 * `before_delete_rule`
 * `after_delete_rule`
 * `before_update_rule`
 * `after_update_rule`
 * `before_update_ruleset`
 * `after_update_ruleset`
 * `before_get_rulesets`
 * `after_get_rulesets`
 * `before_add_rule`
 * `after_add_rule`

<!-- }}} -->

### Frontend signals reference<!-- {{{ -->

 * `beforeGetRulesets`
 * `afterGetRulesets`
 * `beforeRulesetUpdate`
 * `afterRulesetUpdate`
 * `beforeRuleAdd`
 * `afterRuleAdd`
 * `beforeRuleUpdate`
 * `afterRuleUpdate`
 * `beforeRuleDelete`
 * `afterRuleDelete`
 * `beforeRuleBefore`
 * `afterRuleBefore`
 * `beforeRuleAfter`
 * `afterRuleAfter`

<!-- }}} -->

### Components overlays reference<!-- {{{ -->

 * `RulesetDetailAlertComponent`
 * `RulesetDetailComponent`
 * `RulesetDetailRuleAddFormComponent`
 * `RulesetDetailRuleFormComponent`
 * `RulesetDetailRuleTableComponent`
 * `RulesetListComponent`
 * `RulesetListTableComponent`
<!-- }}} -->
