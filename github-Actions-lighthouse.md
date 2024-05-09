```yaml
# =====================================================
# lighthouse 
# author: ocean.tsai
# =====================================================

# 於 github actions 頁面會顯示的actions名稱
name: VIP RMS lighthouse 
# on 用來設定actions 觸發方式
on:
  # Allows you to run this workflow manually from the Actions tab.
  # see https://docs.github.com/zh/webhooks/webhook-events-and-payloads#workflow_dispatch.
  # detail see https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#workflow_dispatch.
  # 手動執行
  workflow_dispatch:
    # input 為 手動 run actions 時會出現的輸入介面
    inputs:
      cfid:
        description: "CFID"
        required: true
        default: ""
      cftoken:
        description: "CFTOKEN"
        required: true
        default: ""
# Sets permissions of the GITHUB_TOKEN to allow deployment to GitHub Pages
# see https://docs.github.com/zh/actions/using-workflows/workflow-syntax-for-github-actions#permissions
permissions:
  contents: read
  pages: write
  id-token: write

# Allow only one concurrent deployment, skipping runs queued between the run in-progress and latest queued. (允許使用平行執行)
concurrency:
  group: "lighthouse"
  # 相同 group 命名在被併發不取消前次工作。 (true 會取消)
  cancel-in-progress: false

jobs:
  lighthouse_job:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    # choosing runner server
    # see https://docs.github.com/en/actions/using-jobs/choosing-the-runner-for-a-job
    runs-on: ubuntu-latest
    steps:
      - name: checkout repository
        uses: actions/checkout@v3
        with:
          ref: master
      # node need > 18
      - name: install node.js
        uses: actions/setup-node@v3
        with:
          node-version: '22.1.0'
      - name: set custom DNS server
        run: |
          echo "nameserver 8.8.8.8" | sudo tee /etc/resolv.conf
      - name: "install yarn"
        run: |
          npm install -g yarn
      - name: "run yarn install"
        run: |
          yarn --frozen-lockfile
      - name: "run lighthouse rms report"
        run: |
          yarn reportRms --CFID ${{ github.event.inputs.cfid }} --CFTOKEN ${{ github.event.inputs.cftoken }}
      - name: Setup Pages
        uses: actions/configure-pages@v3
      - name: upload artifact
        uses: actions/upload-pages-artifact@v1
        with:
          path: reports/
      - name: deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v2
```