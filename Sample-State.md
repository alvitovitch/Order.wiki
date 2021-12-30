```
{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'example@test.com',
                phone_number: 12345678901,
                username: 'funkyChicken',
                user_avatar: 'awsstringfromaplic.caihg'
                tag: '#0001',
                password_digest: 'SDNUOGSA36482H9W',
                session_token: 'AF567DSAF867S',
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            }, 
            2: {
                id: 2,
                email: 'seperateExample@test.com',
                phone_number: 10000000000,
                username: 'scaredChicken',
                tag: '#3534',
                password_digest: 'OUSDF39NKAA',
                session_token: 'JLSGHJHG93H324',
                created_at: <DateTime: 2021-12-25T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-25T00:00:00+00:00>
        },
        servers: {
            1: {
                id: 1,
                server_name: 'funkyChicken + scaredChicken DM',
                type: 0  /// private message server
                server_avatar: 'avatarAWShtml.thingy'
                creator_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            }
            2: {
                id: 2,
                server_name: "All's Well That is Mostly Well",
                type: 1  /// public server
                server_avatar: 'avatarAWShtsfgsgfaml.thingy'
                creator_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            }
        },
        categories: {
            1: {
                id: 1,
                name: 'text-channels',
                server_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            },
            2: {
                id: 2,
                name: 'voice-channels',
                server_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            }
        },
        channels: {
            1: {
                id: 1,
                category_id: 1,
                name: 'general chat:,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
            }
        },
        memberships: {
            1: {
                id: 1,
                server_id: 1,
                user_id: 1,
                role_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
            },
            2: {
                id: 2,
                server_id: 1,
                user_id: 2,
                role_id: 1,
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
            }
        },
        roles: {
            1: {
                 id: 1,
                 server_id: 1,
                 name: 'member',
                 created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                 updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
            }
        },
        messages: {
             1: {
                 id: 1,
                 channel_id: 1,
                 author_id: 1,
                 body: 'oh you look amazing today, did you do something with your hair?',
                 reply: false,
                 replied_id: null,
                 created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                 updated_at: <DateTime: 2021-12-24T00:00:00+00:00>
            },
             2: {
                 id: 2,
                 channel_id: 1,
                 author_id: 2,
                 body: 'nah fam, it be natural',
                 reply: true,
                 replied_id: 1,
                 created_at: <DateTime: 2021-12-24T01:00:00+00:00>,
                 updated_at: <DateTime: 2021-12-24T01:00:00+00:00>
            }
        },
        reactions: {
             1: {
                 id: 1,
                 message_id: 2,
                 reactor_id: 6,
                 created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                 updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
             }
        },
        friendships: {
            1: {
                id: 
                created_at: <DateTime: 2021-12-24T00:00:00+00:00>,
                updated_at: <DateTime: 2021-12-24T00:00:00+00:00> 
            }
        }
    },
    ui: {
        loading: false,
        modal: "signup" // false if no modal is open
    },
    session: {
        current_user: 1
    },
    errors: {
        login: ['invalid email or password']
    }
}
```