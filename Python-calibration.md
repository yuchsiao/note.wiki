# Plot calibration curves

```py

def plot_calibration(*args, n_bins=10, figsize=(6, 6)):
    fig = plt.figure(figsize=figsize)
    n_curves = len(args)
    gs = GridSpec(2 + n_curves, 2)
    
    ax_calibration_curve = fig.add_subplot(gs[:2, :2])
    calibration_displays = {}
    for i, (y_true, y_prob, name) in enumerate(args):
        display = CalibrationDisplay.from_predictions(
            y_true,
            y_prob,
            n_bins=n_bins,
            name=name,
            ax=ax_calibration_curve,
            # color=colors(i),
        )
        calibration_displays[name] = display
        ax_calibration_curve.set_xlim(0, 1)
        ax_calibration_curve.set_ylim(0, 1)
    
    ax_calibration_curve.grid("on")
    ax_calibration_curve.set_title("Calibration Curves")
    ax_calibration_curve.set_ylabel("Fraction of Positives")
    ax_calibration_curve.set_xlabel("Mean Predicted Probability")
    
    # Add histogram
    grid_positions = [2 + idx for idx in range(n_curves)]
    for i, (_, _, name) in enumerate(args):
        row = grid_positions[i]
        ax = fig.add_subplot(gs[row, :2])
    
        ax.hist(
            calibration_displays[name].y_prob,
            range=(0, 1),
            bins=n_bins,
            label=name,
            # color=colors(i),
        )
        ax.set(title=name, ylabel="Count")
        ax.set_xlim(0, 1)
    
    plt.tight_layout()
    plt.show()

```