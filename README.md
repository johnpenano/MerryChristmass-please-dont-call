import javax.sound.sampled.*;
import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.awt.geom.GeneralPath;
import java.awt.geom.Path2D;
import java.io.File;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Random;

public class MerryChristmasPleaseDontCall extends JPanel implements ActionListener {

    private static final int WIDTH = 1280;
    private static final int HEIGHT = 760;
    private static final int FPS = 60;

    private final Timer timer;
    private final Random random = new Random();

    private final List<Snowflake> snowflakes = new ArrayList<>();
    private final List<PineTree> backTrees = new ArrayList<>();
    private final List<PineTree> frontTrees = new ArrayList<>();
    private final List<FloatingHeart> hearts = new ArrayList<>();
    private final List<LineCue> lineTimeline = new ArrayList<>();

    private long startTimeMillis;
    private float windGust = 0f;
    private Point dragOffset;
    private Clip audioClip;

    public MerryChristmasPleaseDontCall() {
        setPreferredSize(new Dimension(WIDTH, HEIGHT));
        setOpaque(false);

        initSnowflakes(240);
        initTrees();
        initLineTimeline();
        enableDragging();
        tryLoadAudio("song.wav");

        startTimeMillis = System.currentTimeMillis();
        timer = new Timer(1000 / FPS, this);
        timer.start();
    }

    private void tryLoadAudio(String fileName) {
        try {
            File file = new File(fileName);
            if (file.exists()) {
                AudioInputStream ais = AudioSystem.getAudioInputStream(file);
                audioClip = AudioSystem.getClip();
                audioClip.open(ais);
                audioClip.start();
            }
        } catch (Exception ignored) {
            // Visual overlay still runs normally without audio
        }
    }

    private void enableDragging() {
        addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                dragOffset = e.getPoint();
            }
        });
        addMouseMotionListener(new MouseMotionAdapter() {
            @Override
            public void mouseDragged(MouseEvent e) {
                Window w = SwingUtilities.getWindowAncestor(MerryChristmasPleaseDontCall.this);
                if (w != null && dragOffset != null) {
                    Point loc = w.getLocation();
                    w.setLocation(loc.x + e.getX() - dragOffset.x, loc.y + e.getY() - dragOffset.y);
                }
            }
        });
    }

    private void initSnowflakes(int count) {
        for (int i = 0; i < count; i++) {
            snowflakes.add(createSnowflake(true));
        }
    }

    private Snowflake createSnowflake(boolean randomY) {
        float depth = 0.35f + random.nextFloat() * 0.95f;
        float x = random.nextFloat() * WIDTH;
        float y = randomY ? random.nextFloat() * HEIGHT : -random.nextFloat() * 140;
        float speedY = (1.7f + random.nextFloat() * 3.5f) * depth;
        float speedX = (-2.4f - random.nextFloat() * 2.6f) * depth;
        float length = (7f + random.nextFloat() * 15f) * depth;
        float alpha = Math.min(0.86f, 0.24f + depth * 0.44f);
        boolean isStreak = random.nextFloat() < 0.75f;
        return new Snowflake(x, y, speedX, speedY, length, alpha, depth, isStreak);
    }

    private void initTrees() {
        int x = -30;
        while (x < WIDTH + 80) {
            int h = 115 + random.nextInt(85);
            int w = 70 + random.nextInt(40);
            backTrees.add(new PineTree(x, HEIGHT - 45, w, h, new Color(16, 25, 40, 175), 0.75f));
            x += 58 + random.nextInt(30);
        }

        x = -40;
        while (x < WIDTH + 90) {
            int h = 150 + random.nextInt(110);
            int w = 90 + random.nextInt(50);
            frontTrees.add(new PineTree(x, HEIGHT - 20, w, h, new Color(9, 15, 25, 210), 1.0f));
            x += 82 + random.nextInt(48);
        }
    }

    private void initLineTimeline() {
        lineTimeline.add(new LineCue("I want one ticket out of your heavy gaze", Side.CENTER, 800, 340, 4600, false, 0, -45));
        lineTimeline.add(new LineCue("I want one ticket off of your carousel", Side.RIGHT, 4950, 340, 8950, true, 0, -20));

        lineTimeline.add(new LineCue("Only, you should know that I died slow", Side.CENTER, 9300, 405, 13050, true, 0, -45));
        lineTimeline.add(new LineCue("Running through the halls of your haunted home", Side.RIGHT, 13400, 360, 17250, true, 0, -20));
        lineTimeline.add(new LineCue("And the toughest part is that we both know", Side.CENTER, 17600, 310, 21350, false, 0, -45));
        lineTimeline.add(new LineCue("What happened to you", Side.RIGHT, 21700, 415, 23950, false, 0, -25));
        lineTimeline.add(new LineCue("Why you're out on your own", Side.CENTER, 24300, 345, 27050, true, 0, -35));
        lineTimeline.add(new LineCue("Merry Christmas, please don't call", Side.RIGHT, 27400, 430, 30250, true, 0, -45));
        lineTimeline.add(new LineCue("Merry Christmas, I'm not yours at all", Side.CENTER, 30600, 395, 33750, true, 0, -25));
        lineTimeline.add(new LineCue("Merry Christmas, please don't call me", Side.RIGHT, 34100, 470, 37850, true, 0, -15));
    }

    private void spawnHeart() {
        if (hearts.size() > 14) return;
        float x = 80 + random.nextFloat() * (WIDTH - 160);
        float y = HEIGHT - 90 - random.nextFloat() * 140;
        float vy = -(0.45f + random.nextFloat() * 0.65f);
        float vx = -0.5f + random.nextFloat() * 1.0f;
        float size = 14f + random.nextFloat() * 11f;
        boolean broken = random.nextFloat() < 0.8f;
        hearts.add(new FloatingHeart(x, y, vx, vy, size, broken));
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        long elapsed = System.currentTimeMillis() - startTimeMillis;
        windGust = (float) Math.sin(elapsed * 0.0014) * 1.35f;

        for (Snowflake s : snowflakes) {
            s.x += s.speedX + windGust * s.depth;
            s.y += s.speedY;
            if (s.y > HEIGHT + 20 || s.x < -40) {
                Snowflake replacement = createSnowflake(false);
                s.x = replacement.x;
                s.y = replacement.y;
                s.speedX = replacement.speedX;
                s.speedY = replacement.speedY;
                s.length = replacement.length;
                s.alpha = replacement.alpha;
                s.depth = replacement.depth;
                s.isStreak = replacement.isStreak;
            }
        }

        if (random.nextFloat() < 0.038f) {
            spawnHeart();
        }
        Iterator<FloatingHeart> it = hearts.iterator();
        while (it.hasNext()) {
            FloatingHeart h = it.next();
            h.x += h.vx + windGust * 0.25f;
            h.y += h.vy;
            h.alpha -= 0.0032f;
            if (h.alpha <= 0f || h.y < 50) {
                it.remove();
            }
        }

        if (elapsed > 39500) {
            startTimeMillis = System.currentTimeMillis();
            if (audioClip != null) {
                audioClip.setFramePosition(0);
                audioClip.start();
            }
        }

        repaint();
    }

    @Override
    protected void paintComponent(Graphics g) {
        Graphics2D g2 = (Graphics2D) g.create();
        g2.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);
        g2.setRenderingHint(RenderingHints.KEY_TEXT_ANTIALIASING, RenderingHints.VALUE_TEXT_ANTIALIAS_ON);

        g2.setComposite(AlphaComposite.Clear);
        g2.fillRect(0, 0, getWidth(), getHeight());
        g2.setComposite(AlphaComposite.SrcOver);

        GradientPaint darkVeil = new GradientPaint(
                0, 0, new Color(6, 11, 22, 125),
                0, HEIGHT, new Color(5, 9, 18, 165)
        );
        g2.setPaint(darkVeil);
        g2.fillRect(0, 0, WIDTH, HEIGHT);

        long elapsed = System.currentTimeMillis() - startTimeMillis;

        for (PineTree tree : backTrees) {
            drawPineTree(g2, tree);
        }

        g2.setColor(new Color(145, 168, 198, 44));
        g2.fillRect(0, HEIGHT - 32, WIDTH, 32);

        for (PineTree tree : frontTrees) {
            drawPineTree(g2, tree);
        }

        for (Snowflake s : snowflakes) {
            int a = Math.max(0, Math.min(255, (int) (s.alpha * 255)));
            g2.setColor(new Color(224, 237, 252, a));
            if (s.isStreak) {
                g2.setStroke(new BasicStroke(Math.max(1f, 1.4f * s.depth), BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND));
                float dx = s.speedX * (s.length / Math.max(1f, s.speedY));
                g2.drawLine((int) s.x, (int) s.y, (int) (s.x + dx * 0.45f), (int) (s.y + s.length));
            } else {
                int r = Math.max(2, (int) (3.5f * s.depth));
                g2.fillOval((int) s.x, (int) s.y, r, r);
            }
        }

        for (FloatingHeart h : hearts) {
            drawHeart(g2, h.x, h.y, h.size, h.alpha, h.broken);
        }

        drawAccumulatingLines(g2, elapsed);

        g2.setFont(new Font("SansSerif", Font.PLAIN, 12));
        g2.setColor(new Color(225, 236, 250, 160));
        g2.drawString("drag overlay  •  ESC to exit  •  optional: song.wav", 24, 28);

        g2.dispose();
    }

    private void drawPineTree(Graphics2D g2, PineTree t) {
        int trunkW = Math.max(8, t.width / 7);
        int trunkH = Math.max(14, t.height / 7);
        g2.setColor(new Color(t.color.getRed(), t.color.getGreen(), t.color.getBlue(), Math.min(255, t.color.getAlpha() + 15)));
        g2.fillRect(t.x + (t.width - trunkW) / 2, t.baseY - trunkH, trunkW, trunkH);

        int tiers = 3;
        for (int i = 0; i < tiers; i++) {
            float progress = i / (float) tiers;
            int tierW = (int) (t.width * (0.62f + progress * 0.45f));
            int tierH = (int) (t.height * 0.44f);
            int topY = t.baseY - trunkH - (int) (t.height * (0.85f - progress * 0.36f));
            int centerX = t.x + t.width / 2;

            Polygon poly = new Polygon(
                    new int[]{centerX, centerX - tierW / 2, centerX + tierW / 2},
                    new int[]{topY, topY + tierH, topY + tierH},
                    3
            );
            g2.setColor(t.color);
            g2.fillPolygon(poly);

            g2.setStroke(new BasicStroke(1.2f * t.scale));
            g2.setColor(new Color(195, 215, 240, (int) (55 * t.scale)));
            g2.drawLine(centerX, topY, centerX - tierW / 2 + 4, topY + tierH - 2);
        }
    }

    private void drawHeart(Graphics2D g2, float x, float y, float size, float alpha, boolean broken) {
        int a = Math.max(0, Math.min(255, (int) (alpha * 255)));
        Color fill = broken ? new Color(175, 38, 58, a) : new Color(210, 48, 72, a);

        Path2D.Float heart = new Path2D.Float();
        heart.moveTo(x, y + size * 0.35f);
        heart.curveTo(x, y, x - size * 0.55f, y, x - size * 0.55f, y + size * 0.35f);
        heart.curveTo(x - size * 0.55f, y + size * 0.72f, x, y + size * 0.95f, x, y + size * 1.15f);
        heart.curveTo(x, y + size * 0.95f, x + size * 0.55f, y + size * 0.72f, x + size * 0.55f, y + size * 0.35f);
        heart.curveTo(x + size * 0.55f, y, x, y, x, y + size * 0.35f);
        heart.closePath();

        g2.setColor(fill);
        g2.fill(heart);

        if (broken) {
            g2.setStroke(new BasicStroke(1.8f));
            g2.setColor(new Color(8, 11, 18, Math.min(255, a + 55)));
            GeneralPath crack = new GeneralPath();
            crack.moveTo(x, y + size * 0.08f);
            crack.lineTo(x - size * 0.14f, y + size * 0.42f);
            crack.lineTo(x + size * 0.12f, y + size * 0.68f);
            crack.lineTo(x - size * 0.04f, y + size * 1.05f);
            g2.draw(crack);
        }
    }

    private void drawAccumulatingLines(Graphics2D g2, long elapsed) {
        for (LineCue cue : lineTimeline) {
            if (elapsed < cue.startMs || elapsed > cue.endMs) continue;

            long age = elapsed - cue.startMs;
            long remaining = cue.endMs - elapsed;

            float lineFadeOut = Math.min(1f, remaining / 650f);
            if (lineFadeOut <= 0.01f) continue;

            int visibleWordCount = Math.min(cue.words.length, 1 + (int) (age / cue.wordStepMs));
            List<List<WordToken>> rows = buildWrappedRows(cue.words, visibleWordCount, cue.startMs, cue.wordStepMs);

            Font font = new Font("Georgia", Font.ITALIC, cue.intense ? 44 : 40);
            g2.setFont(font);
            FontMetrics fm = g2.getFontMetrics();
            int lineHeight = fm.getHeight() + 8;

            int rightMargin = WIDTH - 85;
            int baseY = HEIGHT / 2 + cue.offsetY - ((rows.size() - 1) * lineHeight) / 2;
            float floatY = (float) Math.sin(elapsed * 0.0028) * 4f;

            Color textColor = cue.intense ? new Color(255, 226, 234) : new Color(246, 250, 255);
            Color glowColor = cue.intense ? new Color(245, 145, 170) : new Color(180, 215, 248);

            String spaceStr = " ";
            int spaceWidth = fm.stringWidth(spaceStr);

            for (int r = 0; r < rows.size(); r++) {
                List<WordToken> rowTokens = rows.get(r);
                int rowWidth = 0;
                for (int i = 0; i < rowTokens.size(); i++) {
                    rowWidth += fm.stringWidth(rowTokens.get(i).text);
                    if (i < rowTokens.size() - 1) rowWidth += spaceWidth;
                }

                int cursorX = (cue.side == Side.CENTER)
                        ? (WIDTH - rowWidth) / 2 + cue.offsetX
                        : rightMargin - rowWidth + cue.offsetX;
                int rowY = Math.round(baseY + r * lineHeight + floatY);

                for (int i = 0; i < rowTokens.size(); i++) {
                    WordToken wt = rowTokens.get(i);
                    float wordFadeIn = Math.min(1f, Math.max(0f, (elapsed - wt.appearedAtMs) / 220f));
                    float wordAlpha = wordFadeIn * lineFadeOut;
                    float dropOffset = (1f - wordFadeIn) * -10f;

                    drawLightWord(
                            g2,
                            wt.text,
                            cursorX,
                            Math.round(rowY + dropOffset),
                            font,
                            textColor,
                            wordAlpha * 0.98f,
                            glowColor
                    );

                    cursorX += fm.stringWidth(wt.text) + spaceWidth;
                }
            }
        }
    }

    private List<List<WordToken>> buildWrappedRows(
            String[] words,
            int visibleCount,
            long lineStartMs,
            long wordStepMs
    ) {
        List<List<WordToken>> rows = new ArrayList<>();
        List<WordToken> currentRow = new ArrayList<>();
        int maxWordsPerRow = 4;

        for (int i = 0; i < visibleCount; i++) {
            if (i > 0 && i % maxWordsPerRow == 0) {
                rows.add(currentRow);
                currentRow = new ArrayList<>();
            }
            long appearedAt = lineStartMs + i * wordStepMs;
            currentRow.add(new WordToken(words[i], appearedAt));
        }
        if (!currentRow.isEmpty()) {
            rows.add(currentRow);
        }
        return rows;
    }

    private void drawLightWord(Graphics2D g2, String text, int x, int y, Font font, Color textColor, float alphaFactor, Color glowColor) {
        int a = Math.max(0, Math.min(255, (int) (alphaFactor * 255)));
        if (a <= 0) return;

        g2.setFont(font);

        int glowAlpha = Math.max(0, Math.min(255, (int) (alphaFactor * 85)));
        g2.setColor(new Color(glowColor.getRed(), glowColor.getGreen(), glowColor.getBlue(), glowAlpha));
        g2.drawString(text, x - 1, y);
        g2.drawString(text, x + 1, y);
        g2.drawString(text, x, y - 1);
        g2.drawString(text, x, y + 1);

        g2.setColor(new Color(0, 0, 0, Math.min(255, (int) (alphaFactor * 165))));
        g2.drawString(text, x + 2, y + 2);

        g2.setColor(new Color(textColor.getRed(), textColor.getGreen(), textColor.getBlue(), a));
        g2.drawString(text, x, y);
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            JFrame frame = new JFrame("merry christmas, please don't call");
            frame.setUndecorated(true);
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

            MerryChristmasPleaseDontCall panel = new MerryChristmasPleaseDontCall();
            frame.add(panel);
            frame.pack();
            frame.setLocationRelativeTo(null);

            try {
                frame.setBackground(new Color(0, 0, 0, 0));
            } catch (UnsupportedOperationException ignored) {
                panel.setOpaque(true);
                panel.setBackground(new Color(7, 12, 22));
            }

            frame.getRootPane().registerKeyboardAction(
                    e -> System.exit(0),
                    KeyStroke.getKeyStroke(KeyEvent.VK_ESCAPE, 0),
                    JComponent.WHEN_IN_FOCUSED_WINDOW
            );

            frame.setVisible(true);
        });
    }

    private enum Side {
        CENTER, RIGHT
    }

    private static class Snowflake {
        float x, y, speedX, speedY, length, alpha, depth;
        boolean isStreak;

        Snowflake(float x, float y, float speedX, float speedY, float length, float alpha, float depth, boolean isStreak) {
            this.x = x;
            this.y = y;
            this.speedX = speedX;
            this.speedY = speedY;
            this.length = length;
            this.alpha = alpha;
            this.depth = depth;
            this.isStreak = isStreak;
        }
    }

    private static class PineTree {
        int x, baseY, width, height;
        Color color;
        float scale;

        PineTree(int x, int baseY, int width, int height, Color color, float scale) {
            this.x = x;
            this.baseY = baseY;
            this.width = width;
            this.height = height;
            this.color = color;
            this.scale = scale;
        }
    }

    private static class FloatingHeart {
        float x, y, vx, vy, size;
        float alpha = 0.85f;
        boolean broken;

        FloatingHeart(float x, float y, float vx, float vy, float size, boolean broken) {
            this.x = x;
            this.y = y;
            this.vx = vx;
            this.vy = vy;
            this.size = size;
            this.broken = broken;
        }
    }

    private static class LineCue {
        String[] words;
        Side side;
        long startMs;
        long wordStepMs;
        long endMs;
        boolean intense;
        int offsetX;
        int offsetY;

        LineCue(String fullLine, Side side, long startMs, long wordStepMs, long endMs, boolean intense, int offsetX, int offsetY) {
            this.words = fullLine.split("\\s+");
            this.side = side;
            this.startMs = startMs;
            this.wordStepMs = wordStepMs;
            this.endMs = endMs;
            this.intense = intense;
            this.offsetX = offsetX;
            this.offsetY = offsetY;
        }
    }

    private static class WordToken {
        String text;
        long appearedAtMs;

        WordToken(String text, long appearedAtMs) {
            this.text = text;
            this.appearedAtMs = appearedAtMs;
        }
    }
}
