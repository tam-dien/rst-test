.. file-id: 28104
.. generated: 2025-11-06T03:45:06.070113Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 5

.. figure:: /images/fig_86.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. figure:: /images/fig_40.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: yaml

    key: value
.. figure:: /images/fig_46.png
    :align: left
    :width: 75%

    Performance case.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. note::

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_61.png
    :align: center
    :width: 120px

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_28.png
    :align: center
    :width: 50%

    Demo figure.

.. separator: 10

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. figure:: /images/fig_12.png
    :align: left
    :width: 480px

    Sample caption.
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_17.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 3

.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 7

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Warning

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 10

.. image:: /images/example_9.png
