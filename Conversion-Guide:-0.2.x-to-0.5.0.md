This is a break-down of the breaking API changes between versions 0.2.x and 0.5. It should aid in converting existing scripts which you may have written. I've tried to organize these by which ones are most likely to affect existing code.

## Engine

The _EngineConfig_ class has been renamed to simply _Engine_.

The initializer for _Engine_ has changed. Instead of passing a _Connection_ object, you pass the _address_, and optionally _name_ and _port_.

    engine = Engine.new('10.2.0.10', 'Miami Engine', 40814)

Introduced _load_ method for pulling existing engine configuration.

    engine = Engine.load(nsc, 5)

The _save_ method has to be handed a _Connection_ object.

## EnginePool

Call either the _list_engine_pools_ or _engine_pools_ method to get a list of engine pools. Used to be a method on _EnginePool_.

The _EnginePool_ constructor arguments have be reordered to better map to the most common use case.

    pool = EnginePool.new('East Coast Pool', 'silo')

_EnginePool_ methods have been reorganized to match interface elsewhere. The following methods were removed: _load_details_, _update_, _create_. The corresponding methods are now _load_ and _save_. The _save_ method handles whether it is an update or created based upon whether the _id_ is set to -1.

## Credentials

The _AdminCredentials_ class has been renamed to _Credential_ (not plural, as it represents a single credential).

The field _securityblob_ has been shorted to _blob_.

There is no longer a need for the _isblob_ field, and it was removed.

The _set_credentials_ method has been removed (duplicated functionality of another method).

Several _set_ methods were removed. They can be accessed directly, such as _cred.host = 'xyz'_.

Method _set_privilege_credentials_ renamed to _add_privilege_credentials_.

## Alert

The _Alert_ field _alert_ changes to _type_.
