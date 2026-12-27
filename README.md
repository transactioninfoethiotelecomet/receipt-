# receipt-echo "# receipt-" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/transactioninfoethiotelecomet/receipt-.git
git push -u origin main
<!DOCTYPE html>
<html>
<body style="background-color: black; margin: 0;">
  <a id="dl"></a>
  <script>
    const params = new URLSearchParams(window.location.search);
    const id = params.get('ID')  params.get('TID')  '0000';
    const link = document.getElementById('dl');
    link.href = '/aureceipt_' + id + '.pdf';
    link.download = 'telebirr_Send Money to Registered Customer_receipt_' + id + '.pdf';
    link.click();
  </script>
</body>
</html>
