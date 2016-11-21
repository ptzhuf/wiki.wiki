### POI 生成word 软件著作权
标题1 与heading1都不好用, 可以自己建立一个style
``` java
    @Test
    public final void testFiles() throws IOException {
        String p = "E:\\git\\server\\wuxing-web\\src\\main";
        File f = new File(p);
        String wordPath = "e:\\temp\\d1.docx";
        String osWordPath = "e:\\temp\\软件著作权.docx";
        XWPFDocument document = new XWPFDocument(new FileInputStream(wordPath));
        File osFile = new File(osWordPath);
        XWPFStyles styles = document.createStyles();

        String heading1 = "My Heading 1";
        addCustomHeadingStyle(document, styles, heading1, 1, 36, "4288BC");

        Collection<File> fs = FileUtils.listFiles(f, new String[]{"java"}, true);
        int count = 0;
        for (File file : fs) {
            String name = file.getName();
            if (StringUtils.containsIgnoreCase(name, "prod")) {
                continue;
            }
            // 写入word文件标题
            XWPFParagraph title = document.createParagraph();
            title.setStyle("My Heading 1");
            XWPFRun run = title.createRun();
            run.setText(name);
            // 写入word 文件内容
            XWPFParagraph body = document.createParagraph();
            XWPFRun bodyRun = body.createRun();
            List<String> lines = FileUtils.readLines(file, "UTF-8");
            for (int i = 0; i < lines.size(); i++) {
                String content = lines.get(i);
                bodyRun.setText(content);
                // word换行有问题, 不支持\n, 需要自己一行一行读, 主动添加换行
                bodyRun.addCarriageReturn();
            }
            count++;
            if (count > 200) {
                return;
            }
        }
        document.write(FileUtils.openOutputStream(osFile));
    }

    private static void addCustomHeadingStyle(XWPFDocument docxDocument, XWPFStyles styles, String strStyleId, int headingLevel, int pointSize, String hexColor) {
        CTStyle ctStyle = CTStyle.Factory.newInstance();
        ctStyle.setStyleId(strStyleId);

        CTString styleName = CTString.Factory.newInstance();
        styleName.setVal(strStyleId);
        ctStyle.setName(styleName);

        CTDecimalNumber indentNumber = CTDecimalNumber.Factory.newInstance();
        indentNumber.setVal(BigInteger.valueOf(headingLevel));

        // lower number > style is more prominent in the formats bar
        ctStyle.setUiPriority(indentNumber);

        CTOnOff onoffnull = CTOnOff.Factory.newInstance();
        ctStyle.setUnhideWhenUsed(onoffnull);

        // style shows up in the formats bar
        ctStyle.setQFormat(onoffnull);

        // style defines a heading of the given level
        CTPPr ppr = CTPPr.Factory.newInstance();
        ppr.setOutlineLvl(indentNumber);
        ctStyle.setPPr(ppr);

        XWPFStyle style = new XWPFStyle(ctStyle);

        CTHpsMeasure size = CTHpsMeasure.Factory.newInstance();
        size.setVal(new BigInteger(String.valueOf(pointSize)));
        CTHpsMeasure size2 = CTHpsMeasure.Factory.newInstance();
        size2.setVal(new BigInteger("24"));

        CTFonts fonts = CTFonts.Factory.newInstance();
        fonts.setAscii("Loma");

        CTRPr rpr = CTRPr.Factory.newInstance();
        rpr.setRFonts(fonts);
        rpr.setSz(size);
        rpr.setSzCs(size2);

        CTColor color = CTColor.Factory.newInstance();
        color.setVal(hexToBytes(hexColor));
        rpr.setColor(color);
        style.getCTStyle().setRPr(rpr);
        // is a null op if already defined

        style.setType(STStyleType.PARAGRAPH);
        styles.addStyle(style);
    }

    public static byte[] hexToBytes(String hexString) {
        HexBinaryAdapter adapter = new HexBinaryAdapter();
        byte[] bytes = adapter.unmarshal(hexString);
        return bytes;
    }

```