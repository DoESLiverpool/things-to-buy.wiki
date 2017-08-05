[
    {
        "id": "ddc45b31.2624b8",
        "type": "http in",
        "z": "e16edd52.e458b",
        "name": "Things to Buy Input",
        "url": "/ttb",
        "method": "get",
        "swaggerDoc": "",
        "x": 233,
        "y": 299,
        "wires": [
            [
                "a82aef7f.05545"
            ]
        ]
    },
    {
        "id": "a82aef7f.05545",
        "type": "function",
        "z": "e16edd52.e458b",
        "name": "Extract item param",
        "func": "\nmsg.payload = \"'\" + msg.req.query.item + \"'\"\n\nreturn msg;",
        "outputs": "1",
        "noerr": 0,
        "x": 529,
        "y": 300,
        "wires": [
            [
                "dfd17f01.b2e13",
                "b3f02d28.1f35a"
            ]
        ]
    },
    {
        "id": "f6aafd67.41652",
        "type": "http response",
        "z": "e16edd52.e458b",
        "name": "Return response",
        "x": 1151,
        "y": 297,
        "wires": []
    },
    {
        "id": "c4e710f8.176e9",
        "type": "function",
        "z": "e16edd52.e458b",
        "name": "Return message",
        "func": "var newMsg = { payload: msg.payload};\n\n//newMsg.user = msg.req.body[\"user\"];\nnewMsg.req  = msg.req;\nnewMsg.res = msg.res;\n\nnewMsg.payload = \"<h1>DoES Things To Buy </h1>\";\nnewMsg.payload += msg.payload;\nnewMsg.payload += \"<br/>\";\nnewMsg.payload += \"<br/>\";\nnewMsg.payload += \"Please follow this <a href='https://github.com/DoESLiverpool/things-to-buy/issues'>link</a> to confirm your checkout.\";\n\nreturn newMsg;",
        "outputs": 1,
        "noerr": 0,
        "x": 1004,
        "y": 547,
        "wires": [
            [
                "f6aafd67.41652"
            ]
        ]
    },
    {
        "id": "258583bd.541e0c",
        "type": "exec",
        "z": "e16edd52.e458b",
        "command": "/home/ajlennon/does-ttb-create-issue.py",
        "addpay": true,
        "append": "",
        "useSpawn": false,
        "timer": "",
        "name": "Create DoES ttb issue",
        "x": 641,
        "y": 546.5,
        "wires": [
            [
                "c4e710f8.176e9",
                "90a3205e.8e1e9"
            ],
            [
                "90a3205e.8e1e9"
            ],
            [
                "90a3205e.8e1e9"
            ]
        ]
    },
    {
        "id": "90a3205e.8e1e9",
        "type": "debug",
        "z": "e16edd52.e458b",
        "name": "",
        "active": true,
        "console": "false",
        "complete": "false",
        "x": 1045,
        "y": 644,
        "wires": []
    },
    {
        "id": "dfd17f01.b2e13",
        "type": "switch",
        "z": "e16edd52.e458b",
        "name": "Item param supplied",
        "property": "payload",
        "propertyType": "msg",
        "rules": [
            {
                "t": "nnull"
            }
        ],
        "checkall": "true",
        "outputs": 1,
        "x": 788,
        "y": 298,
        "wires": [
            [
                "258583bd.541e0c"
            ]
        ]
    },
    {
        "id": "b3f02d28.1f35a",
        "type": "switch",
        "z": "e16edd52.e458b",
        "name": "Item param not supplied",
        "property": "payload",
        "propertyType": "msg",
        "rules": [
            {
                "t": "null"
            }
        ],
        "checkall": "true",
        "outputs": 1,
        "x": 797,
        "y": 198,
        "wires": [
            [
                "a1659b90.46e808"
            ]
        ]
    },
    {
        "id": "a1659b90.46e808",
        "type": "function",
        "z": "e16edd52.e458b",
        "name": "Return error message",
        "func": "\nmsg.payload = \"Error\"\n\nreturn msg;",
        "outputs": 1,
        "noerr": 0,
        "x": 1040,
        "y": 118,
        "wires": [
            [
                "f6aafd67.41652"
            ]
        ]
    }
]