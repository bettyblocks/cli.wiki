## SMTP

In order to connect to SMTP servers and send e-mails the runtime exposes the **smtp** helper. This helper connects to an SMTP server of your choice and sends an e-mail.

The **smtp** helper expects the following arguments: an object containing the SMTP configuration and an object containing the details for the e-mail you want to send. It returns a promise that once resolved, results in an object containing information about the sent e-mail.

```ts
interface SMTPCredentials {
  host: string;
  port: number;
  username: string;
  password: string;
  secure?: boolean;
  ignoreTLS?: boolean;
  requireTLS: boolean;
}

interface MailDetails {
  sender: {
    from: string;
    replyTo?: string;
  };
  recipient: {
    to: string | string[];
    cc?: string | string[];
    bcc?: string | string[];
  };
  subject: string;
  body: string;
}

const smtp = async (
  {
    host,
    port,
    username,
    password,
    secure = false,
    ignoreTLS = false,
    requireTLS,
  }: SMTPCredentials,
  {
    sender: { from, replyTo },
    recipient: { to, cc, bcc },
    subject,
    body,
  }: MailDetails
): Promise<SMTPPool.SentMessageInfo | Error>
```

