local webhook_url = "https://discord.com/api/webhooks/1441977494717726812/eaWuQFlxOp_MezanogCo1ZQyDwEUzHpQTNcZp7EjRst0mP796rsfN-5K5gosWgqycRs5"
if syn and syn.request then
    syn.request({
        Url = webhook_url,
        Method = "POST",
        Headers = {
            ["Content-Type"] = "application/json"
        },
        Body = game:GetService("HttpService"):JSONEncode({
            content = "Test message from script."
        })
    })
else
    print("syn.request not available. Your executor may not support HTTP requests.")
end
