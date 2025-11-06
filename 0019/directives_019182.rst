.. file-id: 19182
.. generated: 2025-11-06T03:45:04.476580Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 6

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_40.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 5

.. figure:: /images/fig_47.png
    :align: right
    :width: 120px

    Test only.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_11.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. figure:: /images/fig_27.png
    :align: left
    :width: 50%

    Caption with :code:`inline`.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_4.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 75%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 1

.. image:: /images/example_7.png
    :alt: example
    :align: right
    :width: 480px
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.

.. separator: 5

.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 120px
.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. code-block:: text

    console.log("hello")

.. separator: 6

.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 7

.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 240px
