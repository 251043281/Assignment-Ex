p2 <- bigclass %>% 
  group_by(sex) %>% 
  summarise(avg_math = mean(Math)) %>% 
  ggplot(aes(x = sex, y = avg_math, fill = sex)) +
  geom_bar(stat = 'identity') +
  scale_fill_manual(values = c('F' = '#D55E00', 'M' = '#0072B2')) +
  labs(title = 'Average Math Score by Sex', x = 'Sex', y = 'Avg Score') +
  theme_minimal() +
  theme(axis.title = element_text(size = 18), axis.text = element_text(size = 14), plot.background = element_rect(fill = 'white', color = NA))

widget <- ggplotly(p2)
saveWidget(widget, 'media/plots/math_sex_bar.html', selfcontained = TRUE)
