Send a message to another frame.

`import { sendPostMessage, onPostMessage } from "@sinups/post-message";`

`// Frame A: send a message to frame B`
`sendPostMessage({`
  `target: frameB,`
  `eventName: "hello",`
  `data: { foo: "bar" },`
`});`

`// Frame B: receive message from frame A`
`onPostMessage({`
  `eventName: "hello",`
  `callback: (event, data) => {`
    `console.log(data); // output: { foo: 'bar' }`
  `},`
`});`
