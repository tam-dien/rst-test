.. file-id: 44222
.. generated: 2025-11-06T03:45:09.075495Z

Directive Stress Suite
======================

.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_38.png
    :align: right
    :width: 480px

    Performance case.
.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 50%
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 7

.. code-block:: yaml

    key: value
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 120px

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 240px
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. figure:: /images/fig_68.png
    :align: center
    :width: 120px

    Caption with *emphasis*.

.. separator: 6

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_88.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_61.png
    :align: left
    :width: 480px

    Demo figure.

.. separator: 9

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. bad123::
    option1: value
