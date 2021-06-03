A `profile` object is a generic object that exists primarily to hold `profile_link`s between accounts.

# Create Procedure
At present only a Mojang UUID can be used to create a new profile with accompanying link. This is to limit the number of duplicate profiles if a user creates an account using another link service.

1. Check for existing `profile_link` for this UUID.\
   *T*: Create new `profile_link` to that existing `profile` and return.
2. Create new `profile`.
3. Create new `profile_link` to the newly created `profile`.

# Link Procedure
An up to date list of supported link services is [here](https://github.com/peacefulcraft-network/xcom.peacefulcraft.net/blob/main/src/enum/ProfileLinkService.php) in the code base. A an existing `profile`.`id` is required to link an account from an external service.

1. Check for an existing `profile_link` for the given `link_service` with the given 'service_id'. 'service_id' is the id provided by the remote service (IE Discord snowflake) for this account.\
   *T*: Skip to step 3
2. Create new `profile_link` to the provided `profile`.\
   *break*
3. Check if existing link is to the provided `profile`.`id`.
   *T*: break
4. Create a new `profile_link` of type 'XCOM' between the existing `profile` that was found in step 1 and the `profile` that was provided on the link request[^1].


# Fetch Procedure
Fetches can be complex because of the 1-n nature of the `profile_links`. A single `profile` may have any number of `profile_links` and there may be several `profile_link`s to the same service under different IDs (alt accounts). By default, the API will recursively resolve `profile_links` where `service_id` is 'XCOM' (internal links between profiles) and return a complete list of all the resolved links.

**Fetch by `profile`.`id`**
1. Fetch all `profile_link`s for the given `profile`.`id`.
2. For each `profile_link` where `service_id` is 'XCOM', repeat step 1.\
2.5 Optionally filter the result set by a specific `service_id` (See [`ProfileLinkService`](https://github.com/peacefulcraft-network/xcom.peacefulcraft.net/blob/main/src/enum/ProfileLinkService.php) Enum)
3. Return a full list of `profile_link`s.

**Fetch by `profile_link`**
1. Resolve the given `profile_link` to a `profile`.`id`.
2. Perform *Fetch by `profile`.`id`* procedure.

# Delete Procedure
**Deleting a `profile`**
1. Delete all associated `profile_link`s.
2. Delete all associated resources (statistics entries, etc)
3. Delete the `profile`.

**Deleting a `profile_link`**
1. Delete the `profile_link`.

### Foot Notes
1. An alternative approach to handling internal links would be to consolidate all `profile_links`, etc down to a single `profile`.`id` and remove the extraneous ones. This would reduce the number of queries required to resolve a full profile, but complicates breaking off account links. If an account is mistakenly merged, the merge operation can't be undone atomically. The end user needs to go through and break off the account links service by service. If the merge is between two accounts held by different users then this gets even more complicated. Linking `profile`.`id`s also leaves us open to using `profile`.`id`s as the base for identification in other systems like statistics.